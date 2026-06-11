# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-lfence-load.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-lfence-load.s`
Purpose: huge corpus of memory-touching and branch-adjacent operations likely used for LFENCE load-hardening classification. Important items: system loads, prefetches, bounds ops, FPU memory ops, string ops, locked-like RMWs, `xadd/xchg`, `leave`, `rep` string instructions, and plain ALU memory references. Integration role: categorization/regression input for mitigation passes. Risks/study notes: not an ISA feature test; it is a behavioral inventory of which opcodes count as loads/stores/control-sensitive candidates.
