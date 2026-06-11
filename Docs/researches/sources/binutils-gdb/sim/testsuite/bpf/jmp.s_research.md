# Research: sources/binutils-gdb/sim/testsuite/bpf/jmp.s

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bpf/jmp.s`
Comprehensive eBPF JMP test for 64-bit comparisons: `jeq`, `jgt`, `jge`, `jlt`, `jle`, `jset`, `jne`, and signed forms `jsgt/jsge/jslt/jsle`, with carefully chosen signed/unsigned cases around `-1`. Its integration role is branch-condition semantics; the main risk is readability because labels are reused densely, but the assertions are explicit.
