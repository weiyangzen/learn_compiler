# Research: sources/binutils-gdb/gas/testsuite/gas/i386/mem.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/mem.s`
Purpose: positive one-memory-operand instruction corpus for system/VMX/SSE state operations. Important symbols/config: `_start`, system ops like `sgdt`, `lgdt`, `invlpg`, `fxsave`, `ldmxcsr`, `clflush`, plus Intel syntax mirror; integration role: validates correct required memory-operand parsing and sizes; risks/study notes: a compact reference for instructions that cannot target registers.
