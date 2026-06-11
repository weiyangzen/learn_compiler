# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-shadow-stack-corefile.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-shadow-stack-corefile.c`
Creates a CET/shadow-stack fault on purpose. `function` reads the shadow stack pointer with `rdsspq`/`rdsspd`, prints it, flushes stdout, then executes a raw `ret` before normal epilogue to trigger a control-flow exception; `main` just calls `function`. Dependencies are inline asm and stdio. Integration role is producing a crash/corefile with known SSP state for GDB inspection. Risk is hardware/ABI dependence on shadow-stack support and the deliberate malformed return path.
