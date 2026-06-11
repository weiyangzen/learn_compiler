# Research: sources/bpftrace/tests/self-tests.sh

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/self-tests.sh`
Purpose: root-only wrapper to run parser/self-validation over `.bt` scripts in `tests/self`. Important configuration: discovers scripts with `find ... -name \*.bt` and invokes `bpftrace --test` on each. Dependencies/integration: similar binary/env setup to `runtime-tests.sh`. Risks/study notes: xargs-based execution assumes filenames have no embedded newlines.
