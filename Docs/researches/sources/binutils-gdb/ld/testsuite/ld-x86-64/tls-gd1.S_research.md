# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/tls-gd1.S

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/tls-gd1.S`
Purpose: provides `get_gd/set_gd/test_gd` using classic `@tlsgd` model and `__tls_get_addr` via both GOTPCREL-indirect and PLT calls, with operand-size prefixes. Integration role is runtime validation of GD TLS relocations and possible relaxation. Study note: the prefix bytes are intentional canonical-sequence markers.
