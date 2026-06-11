# Research: sources/bpf-next/lib/test_fortify/read_overflow2-memcpy.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_fortify/read_overflow2-memcpy.c`
- Purpose: fortify testcase for reading past `instance.buf` into `large` via `memcpy`.
- Important symbols: `TEST` is `memcpy(large, instance.buf, sizeof(large))`.
- Dependencies/config: `instance` comes from `test_fortify.h`; source field is only `__BUF_SMALL`.
- Integration role: read-overflow check on source object/field bounds.
- Risks/study notes: destination is large enough, so the interesting condition is purely source-size analysis.
