# Research: sources/binutils-gdb/zlib/contrib/minizip/ioapi.c

Source group: `group-000669-bbdbce75d156`
Grouped report: `Docs/researches/groups/group-000669-bbdbce75d156_research.md`

## `sources/binutils-gdb/zlib/contrib/minizip/ioapi.c`
Purpose: portable FILE-based implementation of the minizip file-function abstraction, including 32/64-bit adapter glue.

Important symbols/configuration:
- Platform macros choose `fopen`/`ftello`/`fseeko` vs `fopen64`/`ftello64`/`fseeko64`.
- `call_zopen64`, `call_zseek64`, `call_ztell64` adapt mixed 32/64 callback sets.
- `fill_zlib_filefunc64_32_def_from_filefunc32()` populates a hybrid callback table.
- `fill_fopen_filefunc()` and `fill_fopen64_filefunc()` install stdio-backed callbacks.

Dependencies:
- `ioapi.h`, stdio FILE APIs, zlib callback typedefs.

Integration role:
- Default IO backend for `zip.c`/`unzip.c`; abstracts filesystem operations from archive logic.

Risks:
- 64-bit fallback truncates offsets when only 32-bit callbacks are available.
- Mode translation is minimal (`rb`, `r+b`, `wb`) and does not support append semantics here.
- Relies on libc large-file APIs being correctly mapped by macros.

Study notes:
- The `zlib_filefunc64_32_def` adapter is central: archive code can operate uniformly while callers provide either 32-bit or 64-bit hooks.
- For Windows native handles, this layer is replaced by `iowin32.c`.
