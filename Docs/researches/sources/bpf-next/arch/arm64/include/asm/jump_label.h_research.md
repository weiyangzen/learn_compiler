# Research: sources/bpf-next/arch/arm64/include/asm/jump_label.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/jump_label.h`
Purpose: arm64 static-key/jump-label asm glue. Key symbols: `JUMP_TABLE_ENTRY`, `ARCH_STATIC_BRANCH_ASM`, `arch_static_branch()`, `arch_static_branch_jump()`, `JUMP_LABEL_NOP_SIZE`. Depends on instruction size constants and generic static-key infrastructure; integrates with runtime branch patching. Risks/study: jump-table entries store relative offsets and a relocated key pointer, matching the arch patching machinery.
