# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-faminmax-illegal.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-faminmax-illegal.s`
Negative operand-validation coverage for `famax`/`famin`: mismatched element sizes, wrong destination/source relationships, illegal `.b` type, arity errors, typos, missing qualifiers, out-of-range registers/predicates, and `movprfx` pairing violations. Its integration role is diagnostic-path coverage for the SVE2 floating min/max parser, especially destination-tied operands and `movprfx` constraints.
