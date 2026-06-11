# Research: sources/binutils-gdb/libdecnumber/bid/decimal64Symbols.h

Source group: `group-000516-28ff02cab978`
Grouped report: `Docs/researches/groups/group-000516-28ff02cab978_research.md`

## `sources/binutils-gdb/libdecnumber/bid/decimal64Symbols.h`
Purpose: BID `decimal64` symbol shim.

Important symbols/configuration:
- Single include: `#include "dpd/decimal64Symbols.h"`.

Dependencies:
- DPD symbol definitions.

Integration role:
- Keeps exported/internal symbol policy synchronized with DPD `decimal64`.

Risks:
- None beyond being a thin alias.

Study notes:
- Completes the 64-bit wrapper trio: API, symbols, implementation.
