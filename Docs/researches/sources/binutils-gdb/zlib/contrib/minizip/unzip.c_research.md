# Research: sources/binutils-gdb/zlib/contrib/minizip/unzip.c

Source group: `group-000669-bbdbce75d156`
Grouped report: `Docs/researches/groups/group-000669-bbdbce75d156_research.md`

## `sources/binutils-gdb/zlib/contrib/minizip/unzip.c`
Purpose: main Minizip ZIP reader/extractor library implementation with Zip64 support, optional BZIP2 support, and legacy PKWARE decryption.

Important symbols/configuration:
- Internal state types: `unz_file_info64_internal`, `file_in_zip64_read_info_s`, `unz64_s`.
- Endianness readers: `unz64local_getShort`, `unz64local_getLong`, `unz64local_getLong64`.
- Archive discovery: `unz64local_SearchCentralDir`, `unz64local_SearchCentralDir64`.
- Open APIs: `unzOpen`, `unzOpen64`, `unzOpen2`, `unzOpen2_64`.
- File navigation: `unzGoToFirstFile`, `unzGoToNextFile`, `unzLocateFile`, `unzGetFilePos64`, `unzGoToFilePos64`, `unzGetOffset64`, `unzSetOffset64`.
- Extraction/opening: `unzOpenCurrentFile3`, `unzReadCurrentFile`, `unzCloseCurrentFile`, `unzGetLocalExtrafield`.
- Zip64 parsing happens in both central directory and extra field handling.
- `NOUNCRYPT` is force-defined near the top, disabling decryption code unless overridden before preprocessing.
- Optional `HAVE_BZIP2` path uses `bz_stream` and `BZ2_bzDecompress*`.

Dependencies:
- `zlib.h`, `unzip.h`, `ioapi` callback ABI, optional `crypt.h`, optional bzip2 APIs, stdio/stdlib/string/errno.

Integration role:
- Core read-side library for the minizip contrib package and the backend used by `miniunz`.

Risks:
- Complex state machine with many manual seeks and offset calculations; central/local header coherence is critical.
- Decryption is legacy ZIP crypto only.
- Uses many fixed-size conversions from 64-bit to 32-bit in compatibility APIs; callers must choose the 64-bit interfaces for large archives.
- `unzReadCurrentFile()` mixes raw copy, inflate, and optional bzip2 branches; edge-case maintenance burden is high.
- `NOUNCRYPT` being defined in-source is surprising and can change feature expectations depending on build flags.

Study notes:
- `unzOpenInternal()` is the architectural entry point: it wires the callback backend, locates EOCD/Zip64 EOCD, and initializes the archive cursor.
- `unz64local_GetCurrentFileInfoInternal()` is the key metadata parser; it handles the Zip64 extra field upgrade path.
- Read-path study sequence: `unzOpenInternal()` -> `unzGoToFirstFile()` -> `unzOpenCurrentFile3()` -> `unzReadCurrentFile()` -> `unzCloseCurrentFile()`.
