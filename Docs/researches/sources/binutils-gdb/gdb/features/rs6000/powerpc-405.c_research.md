# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-405.c

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-405.c`
Generated PowerPC 405 description. It includes core and FPU, then a 405-specific feature block with many implementation SPRs but notably no general `OEA` include, so the visible privileged-state subset is narrower and handpicked. Risk/study point: some register numbers jump directly to classic OEA/OCD values, so this is a compatibility-oriented sparse layout rather than a fresh dense schema.
