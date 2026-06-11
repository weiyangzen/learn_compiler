# Research: sources/binutils-gdb/zlib/contrib/minizip/mztools.c

Source group: `group-000669-bbdbce75d156`
Grouped report: `Docs/researches/groups/group-000669-bbdbce75d156_research.md`

## `sources/binutils-gdb/zlib/contrib/minizip/mztools.c`
Purpose: extra utility implementation providing ZIP repair by reconstructing central directory records from local file headers.

Important symbols/configuration:
- `unzRepair()` scans for local header signature `0x04034b50`, copies file data, synthesizes central-directory entries, and writes a final EOCD record.
- Macros `READ_8/16/32` and `WRITE_8/16/32` parse and emit little-endian ZIP structures.

Dependencies:
- stdio, stdlib, string, `zlib.h`, `unzip.h`.

Integration role:
- Optional library functionality beyond normal zip/unzip operations.

Risks:
- Uses 32-bit sizes/offsets (`int`, `uLong`) throughout; not Zip64-aware despite the wider library context.
- Reads each entry’s compressed data into a single heap buffer, which scales poorly for large files.
- Minimal validation; trusts local headers and stops on first malformed/unexpected content.
- Temporary file merge strategy is simple but can duplicate large data and fail late.

Study notes:
- This is a recovery tool, not the main archive reader; correctness goals are best-effort rather than full ZIP feature support.
- It ignores data descriptors and advanced metadata beyond what is needed to reconstruct a basic central directory.
