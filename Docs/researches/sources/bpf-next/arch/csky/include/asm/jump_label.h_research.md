# Research: sources/bpf-next/arch/csky/include/asm/jump_label.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/include/asm/jump_label.h`
- Purpose: static key/jump-label inline asm support.
- Key symbols: `JUMP_LABEL_NOP_SIZE = 4`, `arch_static_branch()`, `arch_static_branch_jump()`, `__jump_table` metadata emission, `arch_jump_label_transform_static()`.
- Dependencies/integration: jump-label core patches `nop32` or `bsr32` sites.
- Risks: emitted table entry layout and instruction sizes must match text patching code.
- Study notes: compact but ABI/tooling-relevant because it defines patch-site shape.
