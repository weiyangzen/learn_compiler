# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/pfifo_fast.json

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/qdiscs/pfifo_fast.json`
Purpose: covers default `pfifo_fast` creation, stats dump, replacement with a new handle, and deletion success/failure. Important fields are regexes for `bands 3 priomap` and the `-s qdisc show` stats line. Integration role: verifies legacy qdisc behavior and that `replace` actually changes the handle from `1:` to `2:`. Risks/study notes: this file assumes `pfifo_fast` is still available and printable in a stable way; any kernel/userland de-emphasis of the qdisc could make these tests noisy.
