# Research: sources/bpf-next/tools/arch/arm64/include/asm/gpr-num.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/arm64/include/asm/gpr-num.h`
- Purpose: maps arm64 register names (`x0`..`x30`, `w0`..`w30`, `xzr`, `wzr`) to numeric register IDs for assembler macros and inline-asm string generation.
- Important symbols and deps: assembler emits `.equ .L__gpr_num_*`; C-side uses the string macro block `__DEFINE_ASM_GPR_NUMS`. It is consumed by [`asm/sysreg.h`](sources/bpf-next/tools/arch/arm64/include/asm/sysreg.h) to synthesize `mrs_s`/`msr_s`.
- Integration/risk/study notes: tiny but foundational for unsupported/sysreg-encoded instructions. Risk is low, but any naming mismatch breaks macro-expanded assembly rather than type-checked C.
