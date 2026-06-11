# Research: sources/binutils-gdb/gas/testsuite/gas/arm/sp-pc-validations-bad-t.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/sp-pc-validations-bad-t.s`
Very broad negative Thumb-mode operand-validation matrix, with macros for IT-block-conditioned loads plus hundreds of bad/unpredictable `sp`/`pc` combinations across `ldr*`, `str*`, `ldrex*`, `strex*`, `ldrd/strd`, and related forms. Its role is diagnostic enforcement for Thumb-specific special-register rules, including rewrites to hints like `PLD`/`PLI`; risk is regressions in parser-side classification of bad vs unpredictable vs alternative mnemonic.
