# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-cfi-notcurrent.S

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-cfi-notcurrent.S`
32-bit assembly testing asynchronous unwind tables when CFI state changes are not “current” in the intuitive control-flow sense. `f` is `stdcall`-like and returns with `ret $4`; `g` manipulates `%esp` around a call to `f` and updates `.cfi_def_cfa_offset` multiple times; `main` just calls `g` and adds 1. Integration role is ensuring GDB trusts the PC-appropriate CFI row rather than simplistic current-stack assumptions. Study point: the interesting part is the sequence of CFA offset changes around `call f` and stack pointer adjustments.
