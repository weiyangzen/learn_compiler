# Research: sources/bpf-next/lib/zlib_inflate/Makefile

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zlib_inflate/Makefile`
- Build file for software inflate support, gated by `CONFIG_ZLIB_INFLATE`.
- Integration role is to aggregate `inffast.o`, `inflate.o`, `infutil.o`, `inftrees.o`, and `inflate_syms.o`; the comment highlights the ahead-of-time workspace allocation model used throughout this kernel port.
