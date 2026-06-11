# Research: sources/bpf-next/arch/arm/probes/uprobes/actions-arm.c

Source group: `group-000719-eafda8c6c35e`
Grouped report: `Docs/researches/groups/group-000719-eafda8c6c35e_research.md`

## `sources/bpf-next/arch/arm/probes/uprobes/actions-arm.c`
- Purpose: ARM-specific decode helpers for uprobes when probed instructions read or write `PC`, especially for IXOL execution where literal `PC` semantics would otherwise break.
- Key symbols are `uprobes_substitute_pc()`, `decode_pc_ro()`, `decode_wb_pc()`, `uprobe_decode_ldmstm()`, and the `uprobes_probes_actions[]` dispatch table. Dependencies are the ARM probe decoder interfaces from `../decode*.h` plus `struct arch_uprobe`; the main risk is correctness around register substitution and `PC/LR` aliasing for load/store-multiple and writeback cases.
