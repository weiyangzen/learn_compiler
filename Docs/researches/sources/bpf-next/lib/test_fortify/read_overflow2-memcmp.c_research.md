# Research: sources/bpf-next/lib/test_fortify/read_overflow2-memcmp.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_fortify/read_overflow2-memcmp.c`
- Purpose: second-operand `memcmp` read-overflow testcase.
- Important symbols: `TEST` is `memcmp(large, small, sizeof(small) + 1)`.
- Dependencies/config: `test_fortify.h`.
- Integration role: ensures fortify catches too-large length even when the smaller object is not the first argument.
- Risks/study notes: useful paired reading with the first `memcmp` test to understand argument-sensitive diagnostics.
