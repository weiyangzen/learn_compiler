# Research: sources/bpf-next/arch/mips/include/asm/regdef.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/regdef.h`
- Purpose: canonical MIPS GPR number and assembly-name definitions for ABI32, ABI64, and NABI32.
- Key symbols: `GPR_*` constants and assembler aliases like `a0`, `t9`, `sp`, `ra`.
- Dependencies/integration/risk: depends on `_MIPS_SIM`; used widely by assembler code and low-level C/asm interfaces. Risk is ABI misuse: register-role aliases differ between 32-bit and 64-bit ABIs.
