# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/gotpcrel1a.S

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/gotpcrel1a.S`
Purpose: broad GOTPCREL coverage driver that calls and loads `foo`, `bar`, `plt`, and tail-jumps to `myexit` through GOT entries. Depends on companion definitions in `gotpcrel1b.c`, `gotpcrel1c.c`, `gotpcrel1d.S`, plus libc `puts/exit`. Integration role is validating linker relaxation/relocation over both `call *sym@GOTPCREL` and `mov sym@GOTPCREL,%reg` forms. Risk/study note: the mix of direct GOT-indirect calls and register-loaded function pointers is deliberate.
