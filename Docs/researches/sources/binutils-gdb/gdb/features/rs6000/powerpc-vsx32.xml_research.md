# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-vsx32.xml

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-vsx32.xml`
XML manifest for a user-level 32-bit PowerPC view with AltiVec and VSX. It includes `power-core.xml`, `power-fpu.xml`, `power-altivec.xml`, and `power-vsx.xml`, with no OSABI and no Linux pseudo-register fragment. Integration role is a reusable composition point for non-Linux or OS-neutral debugging. Risk is low here except that fragment reuse means any change to included files propagates to multiple targets.
