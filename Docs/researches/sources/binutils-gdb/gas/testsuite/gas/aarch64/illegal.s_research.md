# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/illegal.s

Source group: `group-000214-430e37987d2a`
Grouped report: `Docs/researches/groups/group-000214-430e37987d2a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/illegal.s`
Core AArch64 “reject these” suite covering bad qualifiers, illegal aliases, malformed addressing, wrong system-register usage, invalid immediate ranges, deprecated list forms, and pseudo-instruction edge cases. Macros like `ldst2_reg_list_post_imm_reg_64` and `ldnstn_reg_list` generate many structurally similar failures, making this file central to assembler diagnostics but somewhat hard to localize when a single rule changes.
