# Research: sources/bpf-next/lib/test_fortify/read_overflow2_field-memmove.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_fortify/read_overflow2_field-memmove.c`
- Purpose: field-bounds read-overflow testcase for `memmove`.
- Important symbols: `TEST` is `memmove(large, instance.buf, sizeof(instance.buf) + 1)`.
- Dependencies/config: `test_fortify.h`.
- Integration role: complements the field `memcpy` case for another API surface.
- Risks/study notes: another field-specific detection case; naming convention matters to the shell harness.
