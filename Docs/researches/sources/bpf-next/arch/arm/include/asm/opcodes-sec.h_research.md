# Research: sources/bpf-next/arch/arm/include/asm/opcodes-sec.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/opcodes-sec.h`
Purpose: emits secure-monitor-call opcode sequences in an instruction-set-neutral way. Key symbols/config: `__SMC(imm4)` wraps `__inst_arm_thumb32()` with ARM and Thumb encodings. Dependencies/integration: builds directly on `asm/opcodes.h` opcode injection helpers. Risks/study notes: immediate width is only 4 bits; these macros bypass normal assembler mnemonic support.
