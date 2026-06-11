# Research: sources/bpf-next/lib/zlib_dfltcc/Makefile

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zlib_dfltcc/Makefile`
- Build wiring for s390 DFLTCC acceleration; emits `zlib_dfltcc.o` only under `CONFIG_ZLIB_DFLTCC`.
- Integration role is to bundle `dfltcc.o`, `dfltcc_deflate.o`, and `dfltcc_inflate.o`; study this alongside the deflate/inflate hook macros to see how acceleration is compiled in.
