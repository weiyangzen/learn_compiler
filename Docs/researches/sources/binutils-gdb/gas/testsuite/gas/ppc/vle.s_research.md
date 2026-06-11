# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/vle.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/vle.s`
Purpose: broad Freescale VLE instruction coverage. Symbols/config: many `.equ` register aliases, `e_*` and `se_*` instruction families, external branch target `extern_subr`, labels `start_label/middle_label/not_end_label/end_label`. Integration role: main parser/encoder smoke test for VLE mode across arithmetic, branches, loads/stores, CR ops, and privileged instructions. Risks/study: best overall VLE syntax reference in this manifest.
