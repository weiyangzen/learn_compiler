# Research: sources/bpf-next/arch/powerpc/math-emu/fmadds.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/fmadds.c`
Single-result counterpart to `fmadd`, packing with `__FP_PACK_DS`. Same exception checks and same semantic caveat about whether the operation is truly fused versus decomposed. Study alongside `fmadd.c`.
