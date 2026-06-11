# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/globalbug.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/unsorted/globalbug.s`
HPPA section/subspace setup that explicitly exports `$global$`, then computes the address of `ivaaddr` using `L%...-$global$` and `R%...-$global$` relocations inside a `.proc`. Important symbols are `$global$` and `ivaaddr`; integration-wise this is testing how GAS handles HPPA space/subspace directives plus DP-relative relocation syntax. Risk is high sensitivity to HPPA-specific section metadata and relocation pairing.
