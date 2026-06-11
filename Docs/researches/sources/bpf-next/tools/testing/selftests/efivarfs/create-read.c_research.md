# Research: sources/bpf-next/tools/testing/selftests/efivarfs/create-read.c

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/efivarfs/create-read.c`
Purpose: verifies that opening a new efivarfs variable with `O_CREAT` and then reading immediately returns EOF. Important symbols: open path from argv, `read(fd, buf, sizeof(buf))` must return `0`, else fail. Dependencies: efivarfs semantics and a caller-provided path. Integration role: helper binary used by `efivarfs.sh` for a specific create/read edge case. Risks/study notes: minimal helper; assumes the shell harness handles cleanup expectations.
