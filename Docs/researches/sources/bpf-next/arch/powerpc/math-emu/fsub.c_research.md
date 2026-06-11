# Research: sources/bpf-next/arch/powerpc/math-emu/fsub.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/fsub.c`
Double subtraction implemented by flipping B’s sign when not NaN, checking inf-opposite-sign invalidity (`VXISI`), then using `FP_ADD_D`. Purpose is arithmetic emulation with explicit PPC invalid-operation semantics. Risk profile is the same as other decomposed arithmetic ops.
