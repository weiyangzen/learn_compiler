# Research: sources/binutils-gdb/gdb/features/s390-gs-linux64.xml

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/s390-gs-linux64.xml`
XML manifest for the above S/390 variant. It sets architecture `s390:31-bit`, OSABI `GNU/Linux`, includes core/access/FPR fragments, defines Linux system registers inline, then includes TDB, vector, GS, and GSBC fragments. This file is the clearest summary of that target’s capability set. Study note: compare this manifest to `s390-linux64*.xml` to track feature growth over time.
