# Research: sources/bpf-next/arch/parisc/math-emu/dfsub.c

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/math-emu/dfsub.c`
- Purpose: double-precision subtraction, structurally parallel to `dfadd.c` but with opposite-sign/inversion handling adjusted for subtraction semantics.
- Important symbols/deps: `dbl_fsub`, same core macro set as `dfadd.c`, plus `Dbl_invert_sign` in special-case and swap paths. Risk/study notes: much of the risk is duplicated complexity from `dfadd.c`; when studying, compare the `save >= 0` / `save < 0` branches against addition to see how sign drives add-vs-sub magnitude behavior.
