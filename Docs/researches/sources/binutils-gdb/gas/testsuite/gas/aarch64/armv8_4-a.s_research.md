# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/armv8_4-a.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/armv8_4-a.s`
Macro-heavy positive matrix for Armv8.4-A general instructions: `rmif`, `setf8/16`, unscaled load/store acquire-release variants, and `cfinv`. The macro layer abstracts register/immediate cross-products and offset addressing, making this an integration test for both new opcodes and address-form parsing; the main risk is readability, especially around intentionally odd macro string splicing for memory operands.
