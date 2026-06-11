# Research: sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-tls-reloc.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-tls-reloc.s`
Large XCOFF TLS matrix: external/internal tdata, external tbss, many `.tc` entries using `@m/@ld/@ie/@le`, module handle `_$TLSML`, and helper macros generating GD/LD/IE/LE access code. Purpose is comprehensive AIX TLS relocation coverage. Study which relocations target csects vs external symbols.
