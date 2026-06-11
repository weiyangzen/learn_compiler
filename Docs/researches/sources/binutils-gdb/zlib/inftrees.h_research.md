# Research: sources/binutils-gdb/zlib/inftrees.h

Source group: `group-000673-7331ecb4d131`
Grouped report: `Docs/researches/groups/group-000673-7331ecb4d131_research.md`

## `sources/binutils-gdb/zlib/inftrees.h`
- Purpose: internal header for inflate decode-table construction; explicitly not public API.
- Important symbols/configuration: `code` is the 4-byte decode-table entry format with `op`, `bits`, and `val`; `codetype` distinguishes code-length trees (`CODES`), literal/length trees (`LENS`), and distance trees (`DISTS`).
- Dependencies/integration: declares `inflate_table()` for internal inflate code; defines `ENOUGH_LENS`, `ENOUGH_DISTS`, and `ENOUGH` sizing constants that constrain caller-allocated decode-table storage.
- Risks/study notes: comments encode ABI-relevant semantics of `op` bit patterns; the `ENOUGH_*` constants are tightly coupled to root table sizes used elsewhere, so changing root bits without recalculating these values breaks safety checks.
