# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-two-reg-misc.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-two-reg-misc.s`
Positive test bed for unary/two-register AdvSIMD misc instructions including lane reversal, pairwise widening accumulations, count/leading-bit ops, saturating abs/neg, and compare-against-zero forms. Dependencies are GAS operand-type checks for vector arrangement plus immediate `#0` parsing for compare pseudos; risk is that the long flat list is hard to audit for missing element shapes even though it clearly targets register-field placement.
