# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-vsx64.xml

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-vsx64.xml`
XML source for a 64-bit user-level PowerPC target with FPU, AltiVec, and VSX. It includes `power64-core.xml` plus shared vector/floating-point fragments. Its dependency structure mirrors the 32-bit manifest but swaps in the 64-bit core fragment. Study note: these XML manifests are the compact way to compare architectural deltas across families.
