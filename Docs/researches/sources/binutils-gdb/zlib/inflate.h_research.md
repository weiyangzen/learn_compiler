# Research: sources/binutils-gdb/zlib/inflate.h

Source group: `group-000672-af164769aa4d`
Grouped report: `Docs/researches/groups/group-000672-af164769aa4d_research.md`

## `sources/binutils-gdb/zlib/inflate.h`
- Purpose: private definition of the inflate state machine and `struct inflate_state`. Important content is the `inflate_mode` enum (`HEAD` through `SYNC`), `GUNZIP` gating via `NO_GZIP`, and state fields for wrapper mode, checksum, sliding window, bit accumulator, dynamic code construction, and recovery metadata (`sane`, `back`, `was`).
- Dependencies/integration: included by `inflate.c`, `infback.c`, and `inffast.c`; it is the structural contract those implementation files share. Risks/study notes: this header is internal ABI, not public API; changing field meanings or enum flow has wide consequences because performance-critical code depends on exact layout and mode semantics.
