# Research: sources/bpf-next/arch/powerpc/math-emu/fmsub.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/fmsub.c`
Multiply-subtract implemented by computing `A*C`, negating `B`’s sign if not NaN, then adding. It preserves NaN sign behavior by skipping the sign flip for NaNs and raises `VXIMZ`/`VXISI` like related fused ops. Risk is again semantic fidelity to hardware fused behavior.
