# Research: sources/elfutils/tests/run-dwarfcfi.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-dwarfcfi.sh`
- Purpose/integration: golden-output test for `dwarf_getcfi` on debug-frame-only corpora across x86, x86_64, PPC32/64, ARM, and AArch64. It checks the selected FDE range, return-address register, CFA expression, and first ten register rules.
- Risks/study notes: only one probe PC per file is examined. Still, the output is semantically rich and exercises architecture-specific unwind rule decoding.
