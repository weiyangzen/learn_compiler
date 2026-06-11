# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-mop4.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-mop4.s`
Main positive test matrix for SME `mop4` instructions, covering BF16, FP, signed, unsigned, and mixed-sign multiply-outer-product families in 32-bit ZA accumulators (`za?.s`). Important symbols are the instruction families `bfmop4*`, `fmop4*`, `smop4*`, `sumop4*`, `umop4*`, `usmop4*`; each is exercised across scalar/tuple sources and boundary registers. It depends on gas recognizing SME tuple syntax and mnemonic-specific element-width rules; as study notes, this file is effectively the canonical operand-combination grid for `mop4` parsing.
