# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/powerpc-prologue.c

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/powerpc-prologue.c`
Purpose: PowerPC prologue-skipping/unwinding corpus. `gdb2029` encodes a typical PIC prologue with `bcl-`/`mflr`, and `optimized_1` encodes a heavily scheduled entry sequence; both call marker functions and then unwind. Integration role is to verify GDB recognizes saved LR/register setup amid reordering. Risk/study note: the instruction scheduling is deliberate, so sequence shape matters more than source semantics.
