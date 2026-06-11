# Research: sources/bpf-next/arch/mips/include/asm/asm.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/asm.h`
Purpose: foundational MIPS assembly helper macros and ABI-size abstractions. Key symbols: `LEAF`, `NESTED`, `END`, `REG_*`, `LONG_*`, `PTR_*`, `MFC0/MTC0`, `SC_BEQZ`, `ASM_PANIC`, `ASM_PRINT`. Dependencies/integration: used by nearly all MIPS assembly; depends on ISA-level macros from `compiler.h` and EVA helpers. Risks/study: many macros encode delay-slot and ABI subtleties; `SC_BEQZ` changes for hardware/compiler errata.
