# Research: sources/bpf-next/lib/test_fortify/read_overflow2_field-memcpy.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_fortify/read_overflow2_field-memcpy.c`
- Purpose: field-bounds read-overflow testcase for `memcpy`.
- Important symbols: `TEST` is `memcpy(large, instance.buf, sizeof(instance.buf) + 1)`.
- Dependencies/config: `instance.buf` from `struct fortify_object`.
- Integration role: checks diagnostics specifically mention field overflow, not just whole-object overflow.
- Risks/study notes: intended to hit `__read_overflow_field`-style paths.
