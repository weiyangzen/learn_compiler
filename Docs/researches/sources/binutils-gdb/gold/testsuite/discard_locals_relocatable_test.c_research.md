# Research: sources/binutils-gdb/gold/testsuite/discard_locals_relocatable_test.c

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/discard_locals_relocatable_test.c`
Relocatable-output test for `--discard-locals`/`--discard-all`, manually creating local label `.Lshould_be_discarded` and a relocation that should preserve `.LC0`. The call to `print_func("local string")` makes the compiler emit a string label, and the inline asm `.dc.a .LC0 - .` forces it to matter.
