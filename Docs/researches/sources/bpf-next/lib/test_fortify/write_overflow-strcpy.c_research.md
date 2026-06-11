# Research: sources/bpf-next/lib/test_fortify/write_overflow-strcpy.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_fortify/write_overflow-strcpy.c`
- Purpose: fortify testcase for `strcpy` from oversized array source into `small`.
- Important symbols: `TEST` is `strcpy(small, large_src)`.
- Dependencies/config: `small` and `large_src` from `test_fortify.h`.
- Integration role: string-copy overflow with non-literal source object.
- Risks/study notes: pairs with the literal case to check both constant-propagation and object-size analysis.
