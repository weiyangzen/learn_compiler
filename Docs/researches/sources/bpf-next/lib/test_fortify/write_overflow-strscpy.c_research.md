# Research: sources/bpf-next/lib/test_fortify/write_overflow-strscpy.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_fortify/write_overflow-strscpy.c`
- Purpose: fortify testcase for `strscpy` with an invalid destination length.
- Important symbols: `TEST` is `strscpy(instance.buf, large_src, sizeof(instance.buf) + 1)`.
- Dependencies/config: `test_fortify.h`.
- Integration role: validates fortify integration for the kernel-preferred string API too.
- Risks/study notes: especially relevant because `strscpy` is meant to be safer; the test confirms fortify still rejects impossible sizes.
