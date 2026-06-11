# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-vsx64l.xml

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-vsx64l.xml`
XML manifest for 64-bit PowerPC, Linux, AltiVec, and VSX. It differs from the OS-neutral form by including `power64-linux.xml`. Its role is composition, not algorithmic behavior. Risk comes from transitive fragment edits and from assuming the XML comment about “Linux-only special registers” is merely documentation; it directly affects the generated register table.
