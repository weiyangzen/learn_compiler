# Research: sources/binutils-gdb/zlib/contrib/minizip/minizip.c

Source group: `group-000669-bbdbce75d156`
Grouped report: `Docs/researches/groups/group-000669-bbdbce75d156_research.md`

## `sources/binutils-gdb/zlib/contrib/minizip/minizip.c`
Purpose: command-line zip creation demo utility built on `zip.c`.

Important symbols/configuration:
- CLI flags: `-o`, `-a`, `-0`..`-9`, `-p password`, `-j`.
- Uses `zipOpen2_64()` / `zipOpen64()` and `zipOpenNewFileInZip3_64()`.
- Helper functions `filetime()`, `check_exist_file()`, `getFileCrc()`, `isLargeFile()`.
- Calculates CRC in advance when password encryption is requested.
- `-j` strips directory components from stored archive names.

Dependencies:
- `zip.h`, stdio/libc, optional `iowin32.h`, zlib CRC function `crc32_z`.

Integration role:
- Demo client and reference for archive creation, compression-level selection, Zip64 enablement, and optional legacy encryption.

Risks:
- Password encryption again uses legacy ZIP crypto through `zipOpenNewFileInZip3_64()`.
- Command-line passwords are exposed.
- `isLargeFile()` and some diagnostics print `%llu` for `ZPOS64_T`, which assumes a compatible underlying type.
- Interactive overwrite prompting makes automation awkward.
- Fixed `MAXFILENAME` buffers may truncate local metadata handling.

Study notes:
- This is the clearest consumer-side example of minizip write APIs, including Zip64 decision flow and filename normalization.
