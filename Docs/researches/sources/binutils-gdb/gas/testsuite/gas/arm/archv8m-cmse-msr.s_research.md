# Research: sources/binutils-gdb/gas/testsuite/gas/arm/archv8m-cmse-msr.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/archv8m-cmse-msr.s`
Purpose: CMSE special-register namespace coverage for `mrs/msr`. Important symbols/config: MSP/PSP/MSPLIM/PSPLIM/PRIMASK/BASEPRI/FAULTMASK/CONTROL and `_NS` variants in mixed case, plus `SP_NS`. Dependencies: Armv8-M secure/non-secure register aliases. Integration role: validates parser tables for both directions. Risks/study: exhaustive name inventory; semantics are secondary.
