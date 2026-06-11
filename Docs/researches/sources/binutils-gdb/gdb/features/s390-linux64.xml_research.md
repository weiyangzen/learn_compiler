# Research: sources/binutils-gdb/gdb/features/s390-linux64.xml

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/s390-linux64.xml`
XML manifest for the above hybrid 31-bit-on-z/Architecture target. It includes `s390-core64.xml` rather than `s390x-core64.xml`, which is the key architectural choice. Its Linux feature exposes only `orig_r2`. Study note: distinguishing `s390-core64` from `s390x-core64` is essential when reading S/390 target descriptions.
