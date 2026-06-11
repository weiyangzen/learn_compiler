# Research: sources/bpf-next/lib/test_fortify/write_overflow-memmove.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_fortify/write_overflow-memmove.c`
- Purpose: fortify write-overflow testcase for `memmove`.
- Important symbols: `TEST` is `memmove(instance.buf, large_src, sizeof(large_src))`.
- Dependencies/config: `test_fortify.h`.
- Integration role: parity case for move semantics.
- Risks/study notes: same object-size scenario as the `memcpy` variant.
