# Research: sources/binutils-gdb/gdb/testsuite/gdb.asm/aarch64.inc

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/aarch64.inc`
Purpose: AArch64 macro layer for architecture-neutral assembly tests. Important macros are `gdbasm_enter`, `gdbasm_leave`, `gdbasm_call`, `gdbasm_exit0`, and `gdbasm_startup`; integration role is encoding a simple frame convention and Linux `exit` syscall (`x8=93`) for `asmsrc*.s`.
