# Research: sources/bpf-next/lib/test_fortify/write_overflow-strncpy.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_fortify/write_overflow-strncpy.c`
- Purpose: fortify testcase for `strncpy` overflowing struct field destination.
- Important symbols: `TEST` is `strncpy(instance.buf, large_src, sizeof(instance.buf) + 1)`.
- Dependencies/config: `instance.buf` in `test_fortify.h`.
- Integration role: field-aware write overflow coverage for bounded string copy.
- Risks/study notes: intended to trigger field-specific helper/warning paths.
