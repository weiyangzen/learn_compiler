# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_24.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_24.s`
Purpose: tests BIC and immediate-alias special cases after MOVPRFX. It distinguishes allowed predicated vector `bic`, disallowed unpredicated vector `bic`, and allowed immediate aliases that map onto prefixable logical-immediate instructions (`bic/eon/orr`). Study note: this file is about mnemonic alias semantics, not just textual opcode matching.
