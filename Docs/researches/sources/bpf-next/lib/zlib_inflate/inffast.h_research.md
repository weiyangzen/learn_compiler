# Research: sources/bpf-next/lib/zlib_inflate/inffast.h

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zlib_inflate/inffast.h`
- Minimal private header exposing `inflate_fast()`.
- Integration role is just to let `inflate.c` call the fast path; low standalone risk, but it marks `inflate_fast()` as internal-only ABI.
