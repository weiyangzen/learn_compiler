# Research: sources/bpf-next/arch/arm64/include/asm/gpr-num.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/gpr-num.h`
Purpose: map register names to numbers for assembler and inline-asm consumers. Key symbols: `.L__gpr_num_xN/.wN` symbols or `__DEFINE_ASM_GPR_NUMS` string macro. Depends only on assembler preprocessing context; integrates where code generation wants register-number constants. Risks/study: utility header, but it avoids duplicating register-number tables.
