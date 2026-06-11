# Research: sources/bcc/src/cc/link_all.cc

Source group: `group-000074-152b87be3ebd`
Grouped report: `Docs/researches/groups/group-000074-152b87be3ebd_research.md`

## `sources/bcc/src/cc/link_all.cc`
- Purpose: forces selected helper-library symbols into the final shared object via a static constructor trick.
- Important symbols: anonymous `LinkAll` struct; guarded references to `bcc_usdt_*` under `EXPORT_USDT`.
- Dependencies/config: depends on `bcc_usdt.h`; pattern is borrowed from LLVM and relies on constructor execution plus an impossible `getenv("bar") != (char*)-1` branch to keep references alive.
- Integration role: build/link-time retention aid so exported USDT functions are not discarded by the linker.
- Risks/study notes: intentionally obscure; easy to break during refactors or aggressive LTO/visibility changes.
