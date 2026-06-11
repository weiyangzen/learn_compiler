# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/config2csv.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/config2csv.sh`
- Purpose: converts torture scenario config fragments and optional `.boot` files into a CSV matrix.
- Important symbols: scenario selection via explicit args or `CFLIST`, temporary generated awk program in `$T/p.awk`, merged key/value extraction into columns.
- Dependencies/integration: expects scenario files in current directory; treats bare tokens in `.boot` as `key=?`.
- Risks/study notes: heavy text processing with `sed/grep/awk`; key collisions across config and boot params are flattened into one namespace.
