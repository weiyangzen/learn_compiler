# Research: sources/bpf-next/arch/powerpc/math-emu/fadds.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/fadds.c`
Single-precision-result add implemented by doing the operation in double precision and packing with `__FP_PACK_DS`. Purpose is emulating `fadds` semantics while preserving exception flow. Same dependency/risk profile as `fadd.c`.
