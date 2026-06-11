# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-isa207-vsx64l.xml

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa207-vsx64l.xml`
Declarative source for the above target description. It sets `powerpc:common64` and composes the final layout via `xi:include` of reusable feature fragments (`power64-core.xml`, `power-fpu-isa205.xml`, Linux, AltiVec, VSX, PPR/DSCR/TAR/EBB/PMU). Dependency structure is the main point here: this file is an integration manifest rather than a register list. Study note: this is the authoritative place to understand feature composition; risks come from include ordering and fragment edits changing generated register numbering or availability.
