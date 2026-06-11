# Research: sources/bpf-next/lib/test_fortify/write_overflow-memcpy.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_fortify/write_overflow-memcpy.c`
- Purpose: fortify write-overflow testcase for `memcpy` into `instance.buf`.
- Important symbols: `TEST` is `memcpy(instance.buf, large_src, sizeof(large_src))`.
- Dependencies/config: `large_src` and `instance.buf` from `test_fortify.h`.
- Integration role: write-side whole-object overflow check.
- Risks/study notes: the overflow is obvious at compile time because source literal-backed array size exceeds destination field size.
