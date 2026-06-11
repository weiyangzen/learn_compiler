# Research: sources/bpf-next/lib/test_fortify/read_overflow-memcmp.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_fortify/read_overflow-memcmp.c`
- Purpose: fortify negative test for `memcmp` reading beyond the first argument’s object size.
- Important symbols: `TEST` is `memcmp(small, large, sizeof(small) + 1)`.
- Dependencies/config: shared fortify fixture from `test_fortify.h`.
- Integration role: verifies read-side object-size tracking on the first operand.
- Risks/study notes: compare with `read_overflow2-memcmp.c`, which flips the too-small operand to the second parameter.
