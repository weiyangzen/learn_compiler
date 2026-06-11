# Research: sources/bpf-next/arch/arm64/kernel/probes/simulate-insn.c

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/probes/simulate-insn.c`
Purpose: software emulation for non-steppable probed instructions. Key symbols: branch/literal displacement macros, register access helpers, GCS-aware `update_lr()`, and simulators for `adr/adrp`, conditional branches, indirect branches, `ret`, compare/test branches, literal loads, and `nop`. Dependencies: `pt_regs`, trap helpers, AArch32 condition table, and `asm/gcs.h` for guarded control stack coordination. Integration: used by both kprobes and uprobes when instructions cannot safely run in XOL slots. Risks/study notes: BL/RET simulation must keep LR/GCS state coherent; literal loads dereference original text-relative data directly, so address arithmetic correctness is essential.
