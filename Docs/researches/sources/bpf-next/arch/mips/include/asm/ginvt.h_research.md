# Research: sources/bpf-next/arch/mips/include/asm/ginvt.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/ginvt.h`
- Purpose: wrapper for the MIPS `ginvt` instruction family used to invalidate translations globally/by-VA/by-MMID.
- Important symbols/config: `enum ginvt_type`, assembler macro fallback when `TOOLCHAIN_SUPPORTS_GINV` is absent, and inline helpers `ginvt_full/va/mmid/va_mmid`.
- Dependencies/integration/risk: depends on `mipsregs.h`, page masking, and assembler ISA support. Risk is toolchain variance and operand encoding; the header compensates by synthesizing the instruction when needed.
