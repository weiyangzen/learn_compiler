# Research: sources/bpf-next/lib/test_fortify/write_overflow-strncpy-src.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_fortify/write_overflow-strncpy-src.c`
- Purpose: fortify testcase for `strncpy` overflowing `small` via explicit length.
- Important symbols: `TEST` is `strncpy(small, large_src, sizeof(small) + 1)`.
- Dependencies/config: shared fixture only.
- Integration role: length-driven overflow case on plain array destination.
- Risks/study notes: unlike `strcpy`, the overflow comes from the third argument, not source NUL termination.
