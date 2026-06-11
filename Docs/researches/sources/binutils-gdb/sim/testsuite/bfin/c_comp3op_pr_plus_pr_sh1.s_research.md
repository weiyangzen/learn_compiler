# Research: sources/binutils-gdb/sim/testsuite/bfin/c_comp3op_pr_plus_pr_sh1.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_comp3op_pr_plus_pr_sh1.s`
Purpose: tests pointer-register comp3op addressing form `Pdst = Pa + (Pb << 1)` across many register combinations. Symbols/config: only PREGs/`SP`/`FP` are involved; later blocks intentionally compose outputs into further shifted adds. Dependencies/integration: this is binary-tooling-relevant because it exercises scaled-index style pointer arithmetic encodings. Risks/study notes: values wrap freely in 32 bits, so treat this as address arithmetic, not signed math.
