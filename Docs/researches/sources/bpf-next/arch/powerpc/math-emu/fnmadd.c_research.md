# Research: sources/bpf-next/arch/powerpc/math-emu/fnmadd.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/fnmadd.c`
Negative multiply-add: same `A*C + B` flow as `fmadd`, then flips the result sign if the result class is not NaN. Exception handling mirrors `fmadd`. Study note: sign inversion is post-addition, not operand rewriting.
