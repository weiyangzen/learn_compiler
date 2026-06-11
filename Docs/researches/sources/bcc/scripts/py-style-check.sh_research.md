# Research: sources/bcc/scripts/py-style-check.sh

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/scripts/py-style-check.sh`
Python style/lint gate for `tools/` and executable Python scripts. It runs `pycodestyle` recursively over `tools` with a fixed ignore list, then checks executable `*.py` files under `tools` and `examples` for a `#!/usr/bin/python` shebang. Integration role is CI hygiene. Risks: `find | xargs` is whitespace-sensitive, style failures only print an error message from the `|| echo` branch unless `set -e` catches the command chain behavior as intended, and the shebang policy is legacy-specific.
