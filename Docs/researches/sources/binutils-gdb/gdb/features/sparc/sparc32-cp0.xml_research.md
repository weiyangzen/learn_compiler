# Research: sources/binutils-gdb/gdb/features/sparc/sparc32-cp0.xml

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/sparc/sparc32-cp0.xml`
Reusable SPARC32 control-processor/system register fragment. It defines `y`, `psr`, `wim`, `tbr`, `pc`, `npc`, `fsr`, and `csr` with explicit regnums 64-71. Integration role is shared inclusion for 32-bit SPARC target manifests. Risk: explicit regnums make this fragment sensitive to any attempted reuse with a different core/FPU numbering scheme.
