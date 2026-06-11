# Research: sources/binutils-gdb/zlib/contrib/minizip/zip.c

Source group: `group-000670-b522d946470b`
Grouped report: `Docs/researches/groups/group-000670-b522d946470b_research.md`

## `sources/binutils-gdb/zlib/contrib/minizip/zip.c`
- Purpose: MiniZip writer implementation for creating/appending ZIP archives, including Zip64, optional bzip2 compression, optional classic ZIP crypto, and central directory reconstruction.
- Important internals: `zip64_internal` is the archive state; `curfile64_info` tracks the current member’s stream, CRC, header offsets, Zip64 state, and encryption header; `linkedlist_data` buffers central-directory records in memory until archive close.
- Key workflows: `zipOpen3()` opens/create/append archive and optionally loads an existing central directory; `zipOpenNewFileInZip4_64()` builds local and central headers and initializes compression; `zipWriteInFileInZip()` streams data through deflate/bzip2/raw copy; `zipCloseFileInZipRaw64()` finalizes sizes/CRC and patches headers; `zipClose()` writes buffered central directory plus EOCD/Zip64 EOCD records.
- Dependencies/config: uses `zlib.h`, `zip.h`, `ioapi` callbacks via `zlib_filefunc64_32_def`; `HAVE_BZIP2` enables `BZ2_bzCompress*`; `NOCRYPT` strips PKZIP encryption support; `NO_ADDFILEINEXISTINGZIP` removes append-to-existing behavior.
- Integration role: implementation behind `zip.h` APIs and exported `zip*` symbols in the Visual Studio `.def` files; also interoperates with `crypt.h` and callback-based filesystem abstractions.
- Risks: central directory is accumulated in heap blocks, so large append operations scale memory with entry metadata; thread safety is absent; raw mode depends on callers stripping old Zip64 extra blocks correctly (`zipRemoveExtraInfoBlock()`); header patch-back logic is fragile if offsets exceed 32-bit but `zip64` was not requested.
- Study notes: central directory discovery is done by backward signature scans (`zip64local_SearchCentralDir*`); the code treats self-extracting archives via `add_position_when_writing_offset`; Zip64 local-header extra info is written eagerly and patched later.
