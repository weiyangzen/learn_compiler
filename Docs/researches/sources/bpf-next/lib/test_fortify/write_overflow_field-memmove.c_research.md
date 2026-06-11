# Research: sources/bpf-next/lib/test_fortify/write_overflow_field-memmove.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_fortify/write_overflow_field-memmove.c`
- Purpose: field-overflow testcase for `memmove`.
- Important symbols: `TEST` is `memmove(instance.buf, large, sizeof(instance.buf) + 1)`.
- Dependencies/config: `test_fortify.h`.
- Integration role: same detection goal as the `memcpy` field case.
- Risks/study notes: another parity test across memory APIs.
