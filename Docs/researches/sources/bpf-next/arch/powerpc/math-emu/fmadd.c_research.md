# Research: sources/bpf-next/arch/powerpc/math-emu/fmadd.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/fmadd.c`
Double fused multiply-add style emulation implemented as `T = A * C`, then `R = T + B`, with explicit invalid-operation checks for inf*0 (`VXIMZ`) and inf plus opposite-signed inf (`VXISI`). It uses soft-fp multiply/add primitives rather than a single fused primitive. Risk: if exact ISA requires true fused semantics, correctness depends on what the soft-fp macros guarantee here.
