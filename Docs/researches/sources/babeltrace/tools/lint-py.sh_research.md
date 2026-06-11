# Research: sources/babeltrace/tools/lint-py.sh

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/babeltrace/tools/lint-py.sh`
- Purpose: simple Python lint aggregate script.
- Important symbols/deps: runs `black --diff --check .`, `flake8`, and `isort . --diff --check`; accumulates failures in `exit_code`; `set -x` enables trace logging.
- Integration/risk/study: acts as a CI/local preflight entrypoint; it assumes tool availability in `PATH` and checks the whole tree, so vendored code can affect outcomes unless excluded by tool config elsewhere.
