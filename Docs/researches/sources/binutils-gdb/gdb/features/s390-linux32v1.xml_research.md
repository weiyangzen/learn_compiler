# Research: sources/binutils-gdb/gdb/features/s390-linux32v1.xml

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/s390-linux32v1.xml`
XML source for the `v1` 31-bit Linux target. Important detail is the inline Linux feature with `orig_r2` and `last_break` marked `save-restore="no"`. It composes the same shared fragments as the baseline and only changes the Linux block. Study note: versioned S/390 descriptors evolve incrementally by adding pseudo-registers, which is easy to audit in XML.
