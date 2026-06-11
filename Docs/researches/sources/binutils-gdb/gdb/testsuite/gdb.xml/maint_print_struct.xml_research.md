# Research: sources/binutils-gdb/gdb/testsuite/gdb.xml/maint_print_struct.xml

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.xml/maint_print_struct.xml`
Purpose: XML fixture for maintenance printing/validation of struct and bitfield types. Important symbols/config: structs `two_fielded` and `bitfield`, registers `bad_reg1` and `bad_reg2`. Dependencies/role: tests how GDB prints or diagnoses mismatched `bitsize` versus composite layout. Risks/study notes: register names `bad_reg*` strongly suggest intentional invalidity.
