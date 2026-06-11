# Research: sources/babeltrace/tools/shellcheck.sh

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/babeltrace/tools/shellcheck.sh`
- Purpose: shell script lint runner for all repository `.sh` files.
- Important symbols/deps: `set -eu`; configurable `SHELLCHECK`; finds scripts excluding `.git` and `config/ltmain.sh`; runs `shellcheck -x` from each script’s own directory.
- Integration/risk/study: per-directory `pushd` is important because `-x` follows sourced files relative to the script; output preserves a nonzero aggregate result without aborting on first failure.
