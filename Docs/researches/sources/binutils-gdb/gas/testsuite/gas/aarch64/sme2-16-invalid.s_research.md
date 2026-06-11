# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-16-invalid.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-16-invalid.s`
Negative suite for `sdot`/`udot` with many of the same invalid axes as `bfdot`: wrong widths, illegal tuple spans, bad lane indices, invalid grouped forms, malformed ZA selectors, and invalid subrange syntax. It ensures integer dot-product families enforce distinct width rules from BF16/FP variants. Study note: compare against `sme2-15-invalid.s` to see where rules are shared vs mnemonic-specific.
