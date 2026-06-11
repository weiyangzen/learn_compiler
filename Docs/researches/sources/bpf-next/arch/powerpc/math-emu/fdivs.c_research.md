# Research: sources/bpf-next/arch/powerpc/math-emu/fdivs.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/fdivs.c`
Single-result version of `fdiv`, identical control flow but packing through `__FP_PACK_DS`. Dependencies and risks mirror `fdiv.c`. Good reference for how the tree differentiates “precision of operation” from “precision of final register image.”
