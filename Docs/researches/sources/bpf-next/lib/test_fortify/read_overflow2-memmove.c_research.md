# Research: sources/bpf-next/lib/test_fortify/read_overflow2-memmove.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_fortify/read_overflow2-memmove.c`
- Purpose: source-side fortify read-overflow testcase for `memmove`.
- Important symbols: `TEST` is `memmove(large, instance.buf, sizeof(large))`.
- Dependencies/config: `test_fortify.h`.
- Integration role: mirrors the `memcpy` read-overflow case for the overlapping-copy API.
- Risks/study notes: same shape as the previous file; useful for checking wrapper parity.
