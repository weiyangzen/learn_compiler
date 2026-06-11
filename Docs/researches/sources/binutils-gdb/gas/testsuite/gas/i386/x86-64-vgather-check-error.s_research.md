# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-vgather-check-error.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-vgather-check-error.s`
Thin wrapper that `.include`s `x86-64-vgather-check.s` without changing operand-check settings, presumably to run the shared gather cases under default/error-checking behavior. There are no local symbols or instructions; the dependency is entirely the included file and assembler include processing. Risk is indirect: failures here usually mean changed default gather validation rather than wrapper logic.
