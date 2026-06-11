# Research: sources/bpf-next/arch/powerpc/math-emu/fcmpo.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/fcmpo.c`
Ordered FP compare that updates both FPSCR condition bits and a caller-supplied CR field. It explicitly raises `EFLAG_VXVC` on NaNs, uses `FP_CMP_D`, maps comparison results through `code[]`, and writes both `__FPU_FPSCR` and `*ccr`. Integration role is condition-code side-effect emulation; risk is in the exact CR/FPSCR bit mapping.
