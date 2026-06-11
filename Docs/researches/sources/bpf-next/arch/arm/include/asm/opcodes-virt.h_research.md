# Research: sources/bpf-next/arch/arm/include/asm/opcodes-virt.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/opcodes-virt.h`
Purpose: virtualization-extension opcode emitters. Key symbols/config: `__HVC(imm16)`, `__ERET`, `__MSR_ELR_HYP(regnum)` with explicit ARM/Thumb encodings. Dependencies/integration: used by hyp-mode/virt code that may need unsupported or flag-independent instruction emission. Risks/study notes: encoding macros are low-level; callers must already understand trap/hyp semantics.
