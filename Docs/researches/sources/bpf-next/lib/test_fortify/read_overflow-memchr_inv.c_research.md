# Research: sources/bpf-next/lib/test_fortify/read_overflow-memchr_inv.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_fortify/read_overflow-memchr_inv.c`
- Purpose: fortify negative test for `memchr_inv` reading one byte past `small`.
- Important symbols: `TEST` uses `memchr_inv(small, 0x7A, sizeof(small) + 1)`.
- Dependencies/config: entirely mediated by `test_fortify.h`.
- Integration role: specialized testcase for the `memchr_inv` wrapper.
- Risks/study notes: same harness semantics as the other fortify cases; file naming encodes expected helper/warning selection.
