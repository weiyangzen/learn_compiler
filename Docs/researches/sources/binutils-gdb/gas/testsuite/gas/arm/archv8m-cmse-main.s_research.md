# Research: sources/binutils-gdb/gas/testsuite/gas/arm/archv8m-cmse-main.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/archv8m-cmse-main.s`
Purpose: ARMv8-M Mainline CMSE-main instruction coverage. Important symbols/config: `vlldm`, `vlstm`, conditional `blxns/bxns`, and `tta/ttat` in IT blocks. Dependencies: CMSE instruction set plus IT interaction. Integration role: ensures secure gateway/non-secure branch mnemonics work in conditional Thumb contexts. Risks/study: IT wrapping is part of the test surface.
