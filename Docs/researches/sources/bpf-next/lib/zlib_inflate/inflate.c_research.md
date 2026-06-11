# Research: sources/bpf-next/lib/zlib_inflate/inflate.c

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zlib_inflate/inflate.c`
- Main zlib inflate state machine: handles header parsing, dictionary signaling, block type dispatch, dynamic table parsing, fast/slow decode loops, checksum verification, workspace/window management, and public API init/reset/end helpers.
- Key symbols are `zlib_inflateInit2()`, `zlib_inflateReset()`, `zlib_inflate()`, `zlib_updatewindow()`, `zlib_inflateSyncPacket()`, `zlib_inflateIncomp()`, and macro machinery like `LOAD/RESTORE/NEEDBITS`.
- Integration/risk notes: optional DFLTCC hooks alter `TYPEDO`, checksum, and window-update behavior; correctness depends on tight mode transitions, bit-buffer accounting, and matching the dynamic tables built by `inftrees.c`.
