# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-entry-value-param.S

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-entry-value-param.S`
Purpose: older DWARF/GNU-extension variant of the same parameter-entry-value testcase. Important symbols: optimized `foo.isra.0.constprop.2`, `bar.constprop.1`, GNU call-site DIEs, `DW_OP_GNU_parameter_ref`, and location list `LLST0` for frame-base tracking. Dependencies: GDB support for pre-DWARF5 GNU call-site metadata. Integration role: regression coverage for older debug-info encoding paths. Risks/study notes: the assembly is effectively frozen compiler output and encodes older DWARF2-era assumptions.
