# Research: sources/bpf-next/arch/mips/include/asm/fpregdef.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/fpregdef.h`
- Purpose: assembler register-name aliases for FPU calling conventions under ABI32 vs ABI64/N32.
- Important symbols/config: aliases like `fv0`, `fa0`, `ft*`, `fs*`, and `fcr31`.
- Dependencies/integration/risk: depends on `_MIPS_SIM` and `sgidefs.h`. Integration is assembly readability; wrong ABI selection yields wrong register convention assumptions.
