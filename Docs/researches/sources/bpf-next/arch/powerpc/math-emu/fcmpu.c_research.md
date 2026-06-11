# Research: sources/bpf-next/arch/powerpc/math-emu/fcmpu.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/fcmpu.c`
Unordered FP compare, similar to `fcmpo` but without forcing `VXVC` on NaN. It updates FPSCR compare-result bits and the selected CR field, returning `0`. Study note: compare it directly with `fcmpo.c` to see ordered-vs-unordered exception behavior.
