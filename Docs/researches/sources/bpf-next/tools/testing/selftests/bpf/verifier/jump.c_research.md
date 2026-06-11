# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/jump.c

Source group: `group-004606-337fe5ce5f47`
Grouped report: `Docs/researches/groups/group-004606-337fe5ce5f47_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/jump.c`
Purpose: general jump/control-flow verifier coverage, including pointer comparisons, deep forward/backward jumps, computed control-flow shapes, subprog-like `BPF_CALL` jump validation, and dead-code elimination effects. Important symbols are repetitive `BPF_JMP_IMM/REG`, stack stores at varying offsets, `BPF_RAW_INSN(... BPF_CALL ...)`, and explicit `errstr` text such as “jump out of range” or pointer-comparison rejection for unprivileged mode. Integration role: validates CFG construction and instruction-boundary legality in the verifier. Risks/study notes: several cases intentionally look nonsensical because they are stress tests for jump target accounting and verifier pruning, not meaningful programs.
