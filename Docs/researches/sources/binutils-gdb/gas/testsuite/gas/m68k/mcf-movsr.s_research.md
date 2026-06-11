# Research: sources/binutils-gdb/gas/testsuite/gas/m68k/mcf-movsr.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68k/mcf-movsr.s`
Validates `move.w` transfers involving privileged status registers `%sr` and `%ccr`, both writes from register/immediate and reads back into `%d3`. It is a focused legality/encoding test for ColdFire/M68k system-register operand handling, exported through `test_movsr`. Risk is semantic privilege is not tested here, only assembly-time acceptance and operand-class routing.
