# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-4-invalid.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-4-invalid.s`
Negative coverage for `fdot`, mirroring the `bfmlslb` invalid patterns: operand-class errors, illegal lane source register, index bounds, wrong destination width, and disallowed `movprfx` combinations. It exists to keep dot-product validation consistent with related lane-based SME2 forms.
