# Research: sources/binutils-gdb/zlib/old/os2/zlib.def

Source group: `group-000673-7331ecb4d131`
Grouped report: `Docs/researches/groups/group-000673-7331ecb4d131_research.md`

## `sources/binutils-gdb/zlib/old/os2/zlib.def`
- Purpose: OS/2 module-definition file describing exported zlib symbols for shared-library builds.
- Important symbols/configuration: `LIBRARY Z`, OS/2 segment attributes (`CODE PRELOAD MOVEABLE DISCARDABLE`, `DATA PRELOAD MOVEABLE MULTIPLE`), and a fixed `EXPORTS` list.
- Dependencies/integration: encodes the shared-library ABI boundary for OS/2 consumers, including core stream APIs, `gz*` helpers, and some internal-entry-point-style compatibility exports like `deflateInit_` and `inflateSyncPoint`.
- Risks/study notes: export list reflects an older API surface and omits newer symbols visible in newer `.def` files; ABI changes here require coordination with OS/2 link/load expectations.
