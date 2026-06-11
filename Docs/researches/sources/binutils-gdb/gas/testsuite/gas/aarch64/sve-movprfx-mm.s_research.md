# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx-mm.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx-mm.s`
Purpose: positive MOVPRFX compatibility test specifically for matrix-multiply and dot-product instructions. The repeated pattern `movprfx z17, z0` followed by `smmla/ummla/usmmla/usdot/sudot/fmmla` checks that these destructive operations are accepted after an unpredicated prefix. Dependencies: SVE matrix-multiply-family encodings. Risk/study note: highlights that MOVPRFX legality is instruction-specific, not a blanket rule.
