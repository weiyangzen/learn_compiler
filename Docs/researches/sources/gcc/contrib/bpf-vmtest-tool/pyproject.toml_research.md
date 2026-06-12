# Research: sources/gcc/contrib/bpf-vmtest-tool/pyproject.toml

## Purpose
Project metadata and development-tool configuration for the BPF vmtest Python package. It declares package identity, Python version requirements, dev dependencies, pytest behavior, and Ruff lint scope.

## Important APIs/data structures
- `[project]`: package name `bpf-vmtest-tool`, version `0.1.0`, description, `readme`, and `requires-python >=3.9`.
- `[dependency-groups].dev`: developer-only tools `pre-commit`, `pytest`, `pytest-sugar`, `ruff`, `tox`.
- `[tool.pytest.ini_options]`: `--import-mode=importlib`, test discovery path, and `pythonpath`.
- `[tool.ruff.lint]`: selected rule families `E` and `F`, fully fixable, underscore-based dummy variable regex.

## Control flow
There is no runtime control flow, but build and test tooling read these tables to decide environment compatibility, install development extras, locate tests, import modules, and enforce lint rules.

## Dependencies
- Python packaging tooling that understands `pyproject.toml`.
- Development tools listed in the `dev` dependency group.

## Integration points
- `pytest` configuration affects `tests/test_cli.py` import behavior.
- Ruff settings constrain Python style/lint checks for `bpf.py`, `kernel.py`, `main.py`, `vm.py`, and supporting modules.
- `tox` and `pre-commit` are declared as the expected local automation tools.

## Risks
- Runtime dependencies are declared as empty even though the tool shells out to external programs and uses modules like `pytest` only in dev; packaging consumers must still satisfy system-level prerequisites manually.
- `pythonpath = ["."]` relies on project-root execution semantics.
- Minimal lint selection means many style or correctness categories are intentionally unchecked.

## Test/build signals
- `pytest` will discover tests under `tests/` and import modules via importlib mode.
- Ruff should only report `pycodestyle` and `pyflakes` classes configured here.
- Python 3.9+ is the declared compatibility gate for local environments and CI.
