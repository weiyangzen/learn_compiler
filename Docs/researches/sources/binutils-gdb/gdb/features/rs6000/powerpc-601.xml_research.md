# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-601.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-601.xml`
XML target for PowerPC 601 with an inline custom `org.gnu.gdb.power.core` feature to accommodate `mq`. It then includes standard FPU and OEA plus a `601` implementation block. Study note: this is one of the few files where the core schema itself is specialized rather than extended, so it deserves special attention when comparing PowerPC targets.
