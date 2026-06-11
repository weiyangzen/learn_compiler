# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_28.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_28.s`
Purpose: BF16-specific MOVPRFX coverage enabled by `.arch armv8-a+sve+bf16`. It marks valid and invalid pairings for `bfcvt` and explicitly rejects `bfcvtnt` as not prefixable, while also testing width requirements for predicated prefixes. Risk: extension-gated instructions often need separate legality tables from base SVE.
