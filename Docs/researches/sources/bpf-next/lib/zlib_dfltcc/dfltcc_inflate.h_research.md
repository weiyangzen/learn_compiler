# Research: sources/bpf-next/lib/zlib_dfltcc/dfltcc_inflate.h

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zlib_dfltcc/dfltcc_inflate.h`
- Macro hook header for inflate, analogous to the deflate hook header.
- Defines `INFLATE_RESET_HOOK`, `INFLATE_TYPEDO_HOOK`, `INFLATE_NEED_CHECKSUM`, and `INFLATE_NEED_UPDATEWINDOW`, plus the `dfltcc_inflate_action` enum and function prototypes.
- Integration note: `INFLATE_TYPEDO_HOOK` splices hardware expansion directly into the `TYPEDO` state of `inflate.c`, so understanding this header is necessary to follow the mixed hardware/software control path.
