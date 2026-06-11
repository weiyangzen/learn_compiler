# Research: sources/binutils-gdb/libsframe/testsuite/libsframe.decode/frecnt-v2.c

Source group: `group-000529-669534d9b467`
Grouped report: `Docs/researches/groups/group-000529-669534d9b467_research.md`

## `sources/binutils-gdb/libsframe/testsuite/libsframe.decode/frecnt-v2.c`
- Version-specific decoder test for a V2-generated SFrame fixture `DATA-V2`.
- Mirrors `frecnt-2.c` but explicitly targets backward compatibility with V2 section layout.
- Key value: ensures modern decoder path (`sframe_fde_tbl_init` upgrade logic) still reports correct FRE counts for V2 inputs.
- Dependencies and integration role match the other decode count tests.
- Risks/study notes: copyright year differs (`2025`), but behaviorally the file exists to guard V2 support from regressions.
