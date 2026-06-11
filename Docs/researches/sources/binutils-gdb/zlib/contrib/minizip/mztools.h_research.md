# Research: sources/binutils-gdb/zlib/contrib/minizip/mztools.h

Source group: `group-000669-bbdbce75d156`
Grouped report: `Docs/researches/groups/group-000669-bbdbce75d156_research.md`

## `sources/binutils-gdb/zlib/contrib/minizip/mztools.h`
Purpose: public declaration for the ZIP repair helper.

Important symbols/configuration:
- Declares `unzRepair(const char* file, const char* fileOut, const char* fileOutTmp, uLong* nRecovered, uLong* bytesRecovered)`.

Dependencies:
- `zlib.h`, `unzip.h`.

Integration role:
- Small extension header exposing non-core minizip tooling.

Risks:
- API uses `uLong` counters, which reinforces the 32-bit limitation visible in `mztools.c`.
- No options struct or callback surface; behavior is fixed.

Study notes:
- Consumers needing repair semantics should review `mztools.c` limitations before treating this as a general-purpose recovery API.
