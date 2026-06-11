# Research: sources/binutils-gdb/zlib/contrib/minizip/zip.h

Source group: `group-000670-b522d946470b`
Grouped report: `Docs/researches/groups/group-000670-b522d946470b_research.md`

## `sources/binutils-gdb/zlib/contrib/minizip/zip.h`
- Purpose: public MiniZip writer API for creating ZIP archives and members, with progressive variants for raw mode, compression tuning, encryption, version fields, and Zip64.
- Important symbols: opaque `zipFile`; status codes `ZIP_OK`, `ZIP_PARAMERROR`, `ZIP_BADZIPFILE`; metadata structs `tm_zip` and `zip_fileinfo`; append modes `APPEND_STATUS_CREATE`, `CREATEAFTER`, `ADDINZIP`.
- API surface: archive open (`zipOpen*`), member open (`zipOpenNewFileInZip*` family), data write (`zipWriteInFileInZip`), member/archive close (`zipCloseFileInZip*`, `zipClose`), and extra-field cleanup helper `zipRemoveExtraInfoBlock`.
- Dependencies/config: requires `zlib.h` and `ioapi.h`; optional `bzlib.h` via `HAVE_BZIP2`; `STRICTZIP`/`STRICTZIPUNZIP` tighten the handle type.
- Integration role: ABI-facing declaration layer matched by `zip.c` and exported by Windows `.def` files; callers choose older 32-bit-compatible entry points or Zip64-aware variants without changing handle type.
- Risks/study notes: API contracts push format correctness to callers in several places, especially raw mode CRC/size arguments and `zip64` selection; the layered `_2/_3/_4/_64` variants are mostly parameter-expansion shims, so `zipOpenNewFileInZip4_64()` is the implementation focal point.
