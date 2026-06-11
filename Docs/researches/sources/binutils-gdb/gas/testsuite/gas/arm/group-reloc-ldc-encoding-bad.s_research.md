# Research: sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-ldc-encoding-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/group-reloc-ldc-encoding-bad.s`
Purpose: negative encoding-range test for LDC/VFP group relocations. Important symbols/config: macros apply `pc_g*`/`sb_g*` to `ldc/stc/ldc2/...`, `flds/fsts/fldd/fstd/vldr/vstr` with addends `0x1` and `0x808`. Dependencies: group reloc encoders for coprocessor/VFP loads-stores. Integration role: ensures magnitude limits are enforced. Risks/study: file is large because it covers many mnemonic families with same rule.
