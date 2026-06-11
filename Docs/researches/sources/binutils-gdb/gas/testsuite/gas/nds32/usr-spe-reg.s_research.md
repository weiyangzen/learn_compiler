# Research: sources/binutils-gdb/gas/testsuite/gas/nds32/usr-spe-reg.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/nds32/usr-spe-reg.s`
Purpose: user special-register name acceptance test for `mfusr`. Symbols/config: `d0/d1` halves, `$pc`, DMA/PFM registers. Integration role: complements `sys-reg.s` by validating user-space special register namespace. Risks/study: distinction between system and user special registers matters.
