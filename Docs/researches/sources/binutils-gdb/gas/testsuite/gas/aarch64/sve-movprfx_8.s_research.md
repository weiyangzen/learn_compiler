# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_8.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_8.s`
Purpose: variant of `_7` where the eventual consumer appears in the new section. The test ensures that even a textually adjacent valid instruction cannot satisfy a prefix opened in another section. Risk: prevents accidental cross-section pairing by naive assemblers.
