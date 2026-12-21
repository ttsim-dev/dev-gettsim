@.ai-instructions/AGENTS.md

# dev-gettsim

## Shared standards

Project tier: A (full).

These files bind as much as this one. Read every matching row before your first edit,
test or review in that area, unless its text is already in your context: Claude Code
loads the `@` file above by itself, Codex does not. Name the files you read in your
final report and in any handoff.

| Before you work on                                                        | Read in full                                 |
| ------------------------------------------------------------------------- | -------------------------------------------- |
| Anything in this repository                                               | `.ai-instructions/AGENTS.md`                 |
| Equations, probability laws, numerical tolerances                         | `.ai-instructions/modules/math.md`           |
| JAX arrays, `xnp` code, `jit`/`vmap`/`grad`, precision                    | `.ai-instructions/modules/jax.md`, `math.md` |
| Functions combined by dags: argument names, removed or replaced functions | `.ai-instructions/modules/dags.md`           |
| Type aliases, exception classes, `@beartype` or its errors, `__init__.py` | `.ai-instructions/modules/beartype.md`       |
| pandas code                                                               | `.ai-instructions/modules/pandas.md`         |
| Figures                                                                   | `.ai-instructions/modules/plotting.md`       |
| CUDA environments in `pyproject.toml`                                     | `.ai-instructions/modules/pixi-cuda.md`      |

## Overview

This is a [pixi](https://pixi.sh) workspace containing four related projects for the
German tax and transfer microsimulation system, each a git submodule pinned to a
specific commit:

- **ttsim** (`ttsim/`) - Core computation engine with DAG-based architecture supporting
  NumPy and JAX backends
- **gettsim** (`gettsim/`) - German policy implementations (functions, parameters,
  tests)
- **gettsim-personas** (`gettsim-personas/`) - Example household personas for testing
  and exploration
- **soep-preparation** (`soep-preparation/`) - Data preparation for SOEP survey data

Each subdirectory has its own `AGENTS.md` with project-specific guidance. Refer to
`ttsim/AGENTS.md` and `gettsim/AGENTS.md` for detailed architecture and conventions.

## Build & Test

```bash
# Run all tests across all projects
pixi run -e py314 tests

# Run tests with JAX backend
pixi run -e py314-jax tests-jax

# Run tests for a specific project
pixi run -e py314 tests ttsim/tests/
pixi run -e py314 tests gettsim/src/gettsim/tests_germany/
pixi run -e py314 tests gettsim-personas/tests/
pixi run -e py314 tests soep-preparation/tests/

# Run specific test
pixi run -e py314 tests -k "test_end_to_end"

# Type checking (all projects; ty runs as a prek hook)
prek run ty --all-files

# Type checking with JAX backend
prek run ty-jax --all-files

# Quality checks (linting, formatting, type checking)
prek run --all-files

# Available environments: py314, py314-jax, py314-cuda
```

## Command Rules

Always use these command mappings:

- **Python**: Use `pixi run python` instead of `python` or `python3`
- **Type checker**: Use `prek run ty --all-files` instead of running ty/mypy/pyright
  directly
- **Tests**: Use `pixi run tests` instead of `pytest` directly
- **Linting/formatting**: Use `prek run --all-files` instead of `ruff` directly
- **All quality checks**: Use `prek run --all-files`

Before finishing any task that modifies code, always run these two verification steps in
order:

1. `prek run --all-files` (quality checks: type checking, linting, formatting, yaml,
   etc.)
1. `pixi run -e py314 tests`, then `pixi run -e py314-jax tests-jax` (full test suite on
   NumPy and on JAX; one suite at a time)

## Architecture

- **Two-level DAG system**: Interface DAG (high-level orchestration) and TT DAG (core
  computation)
- **Single entry point**: `gettsim.main()` or `ttsim.main()` with `MainTarget`,
  `InputData`, `TTTargets` helpers
- **Backend abstraction**: `"numpy"` or `"jax"` backends; use `xnp(backend)` for array
  operations
- **Qualified names (qnames)**: Double-underscore separated paths (e.g.,
  `"kindergeld__betrag_m"`)
- **German naming**: Policy code uses German (Kindergeld, Bürgergeld), infrastructure
  uses English

## Python Version

The root workspace sets `requires-python = ">=3.12"` to match the most permissive
sub-project (ttsim, gettsim, gettsim-personas all require `>=3.12`; soep-preparation
requires `>=3.14`). The `ty` type checker uses this to determine what's valid at
runtime, so it must stay consistent with the individual projects' constraints.

## pytest Configuration

The workspace uses `--import-mode=importlib` to handle test files with identical names
across projects. This is configured in the root `pyproject.toml`.

The `tests` and `tests-jax` tasks run `run_tests.py`, which starts one pytest process
per project: ttsim and gettsim-personas both import from a top-level `tests` package,
and a single process can only hold one of them. Path arguments select the projects; all
other arguments are forwarded to every pytest call.
