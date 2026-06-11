# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-widening-narrowing.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-widening-narrowing.s`
Covers widening, widening-add/sub, high-narrow, widening multiply, widening abs-diff, and saturating doubled multiply families for AdvSIMD. Important symbols are paired low/high-half variants (`...2`) and width-changing destination/source shapes; this integrates as ABI-relevant encoding coverage because width transitions affect register class and arrangement bits, with the main risk being human error in the repetitive cross-product tables.
