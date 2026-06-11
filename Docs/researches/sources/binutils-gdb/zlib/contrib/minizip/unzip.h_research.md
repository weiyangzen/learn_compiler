# Research: sources/binutils-gdb/zlib/contrib/minizip/unzip.h

Source group: `group-000670-b522d946470b`
Grouped report: `Docs/researches/groups/group-000670-b522d946470b_research.md`

## `sources/binutils-gdb/zlib/contrib/minizip/unzip.h`
- Purpose: public MiniZip unzip API for browsing ZIP central directories, opening members, reading decompressed/raw member data, and supporting Zip64 offsets/sizes.
- Important symbols: `unzFile` opaque handle; status codes like `UNZ_OK`, `UNZ_BADZIPFILE`, `UNZ_CRCERROR`; metadata structs `tm_unz`, `unz_global_info{,64}`, `unz_file_info{,64}`, `unz_file_pos`, `unz64_file_pos`.
- API surface: open/close (`unzOpen*`, `unzClose`), directory navigation (`unzGoToFirstFile`, `unzGoToNextFile`, `unzLocateFile`), metadata (`unzGetGlobalInfo*`, `unzGetCurrentFileInfo*`), data access (`unzOpenCurrentFile*`, `unzReadCurrentFile`, `unzCloseCurrentFile`), random-position helpers (`unzGetOffset*`, `unzSetOffset*`), and GDAL-added `unzGetCurrentFileZStreamPos64`.
- Dependencies/config: requires `zlib.h` and `ioapi.h`; optional `bzlib.h` under `HAVE_BZIP2`; `STRICTUNZIP`/`STRICTZIPUNZIP` switch the handle from `voidp` to a stricter opaque pointer type.
- Integration role: stable ABI contract used by callers and Windows export defs; 32-bit and 64-bit entry points coexist for compatibility.
- Risks/study notes: many APIs expose caller-managed buffers and lengths, so truncation/size mismatches are a primary misuse risk; comments note Windows Unicode path handling via `void *` in `unzOpen64`, which matters for callback-backed I/O adapters.
