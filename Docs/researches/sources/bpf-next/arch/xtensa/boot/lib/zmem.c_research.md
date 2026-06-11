# Research: sources/bpf-next/arch/xtensa/boot/lib/zmem.c

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/boot/lib/zmem.c`
Purpose: simple allocator plus gzip wrapper used by the RedBoot boot decompressor.
Key pieces: bump allocator over `avail_ram`/`end_avail`; `gunzip()` manually skips gzip headers, initializes zlib workspace, inflates into destination, and hard-loops on failure.
Integration/risk/study: no diagnostics and no recovery; header parsing is minimal but format-aware, so malformed input or insufficient heap becomes a silent boot hang.
