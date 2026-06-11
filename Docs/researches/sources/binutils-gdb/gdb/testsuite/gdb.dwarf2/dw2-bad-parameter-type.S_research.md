# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-bad-parameter-type.S

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-bad-parameter-type.S`
Purpose: malformed DWARF test where a formal parameter references type offset `0x0`, which is invalid in this CU. There is no real code payload beyond synthetic address constants.
Important symbols/configuration: CU DIE plus subprogram `f` with one bad `DW_TAG_formal_parameter`. Dependencies/integration: GDB should diagnose or ignore the bad type without crashing during symbol/type expansion. Risks/study notes: comments note that low PC `1` avoids special “section at zero” cases.
