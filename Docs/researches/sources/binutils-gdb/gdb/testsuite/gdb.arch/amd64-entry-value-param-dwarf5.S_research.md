# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-entry-value-param-dwarf5.S

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-entry-value-param-dwarf5.S`
Purpose: DWARF 5 fixture for optimized parameter entry-value recovery. Important symbols: optimized `foo.isra.0.constprop.2`, `bar.constprop.1`, tail-jumping `main`, and DWARF 5 `DW_TAG_call_site` / `DW_TAG_call_site_parameter` entries using GNU `DW_OP_GNU_parameter_ref`; the line table is DWARF 5-style as well. Dependencies: GDB support for DWARF 5 plus GNU extensions. Integration role: tests call-site value reconstruction with newer DWARF encodings and constant-propagated parameters. Risks/study notes: very compiler-version specific; many source-level parameters no longer exist as runtime variables.
