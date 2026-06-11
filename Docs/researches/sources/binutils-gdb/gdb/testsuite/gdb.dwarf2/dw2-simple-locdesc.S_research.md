# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-simple-locdesc.S

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-simple-locdesc.S`
- Purpose: validates simple location descriptions for large structure member offsets, including encoded expression blocks.
- Important symbols/configuration: synthetic `struct s` has members `data4` and `shl`; `data4` uses fixed `DW_AT_data_member_location = 0x10000`; `shl` uses a block expression `DW_OP_lit16`, `DW_OP_lit20`, `DW_OP_shl`, `DW_OP_plus`; global variable `s` lives at `DW_OP_addr var`.
- Dependencies/integration: entirely hand-authored DWARF derived from compiler output; tests member-location decoding rather than runtime behavior.
- Risks/study notes: the structure byte size `0x1000004` is intentionally huge for a small testcase, so offset arithmetic and expression evaluation are the core concerns.
