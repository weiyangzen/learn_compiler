# Research: sources/bpftrace/src/stdlib/stack/dwunwind_defs.h

Source group: `group-004697-d56c186fcc51`
Grouped report: `Docs/researches/groups/group-004697-d56c186fcc51_research.md`

## `sources/bpftrace/src/stdlib/stack/dwunwind_defs.h`
Purpose: shared constants for the DWARF unwinder’s BPF-side protocol. Important symbols: `MAX_MAPPINGS`, `NUM_REGISTERS`, `MAX_EXPR_INSTRUCTIONS`, and opcode macros like `EXPR_OP_DEREF`, `EXPR_OP_CONST`, `EXPR_OP_BREG`. Dependencies: none. Integration role: contracts the compact expression/unwind encoding between user-space producer code and `dwunwind.bpf.c`. Risks/study notes: macro values are ABI between code generators and the BPF evaluator; changing them would silently corrupt unwind decoding.
