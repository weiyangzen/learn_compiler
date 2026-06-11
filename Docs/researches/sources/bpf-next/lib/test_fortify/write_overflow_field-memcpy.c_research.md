# Research: sources/bpf-next/lib/test_fortify/write_overflow_field-memcpy.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_fortify/write_overflow_field-memcpy.c`
- Purpose: field-overflow testcase for `memcpy` writing one byte beyond `instance.buf`.
- Important symbols: `TEST` is `memcpy(instance.buf, large, sizeof(instance.buf) + 1)`.
- Dependencies/config: uses `large` as adequately sized source and `instance.buf` as too-small destination.
- Integration role: distinguishes field-overflow diagnostics from whole-object checks.
- Risks/study notes: source is intentionally non-problematic so only destination field size is under test.
