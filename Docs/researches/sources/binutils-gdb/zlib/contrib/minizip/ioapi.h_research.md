# Research: sources/binutils-gdb/zlib/contrib/minizip/ioapi.h

Source group: `group-000669-bbdbce75d156`
Grouped report: `Docs/researches/groups/group-000669-bbdbce75d156_research.md`

## `sources/binutils-gdb/zlib/contrib/minizip/ioapi.h`
Purpose: public header defining the minizip pluggable file I/O callback ABI and large-file portability types/macros.

Important symbols/configuration:
- Large-file feature macros for non-Windows/non-Apple builds.
- `ZPOS64_T` typedef selection via custom type, `stdint.h`, MSVC `unsigned __int64`, or `unsigned long long`.
- Callback typedefs: `open_file_func`, `read_file_func`, `write_file_func`, `tell/seek` 32-bit and 64-bit variants.
- Structures: `zlib_filefunc_def`, `zlib_filefunc64_def`, `zlib_filefunc64_32_def`.
- Macros `ZOPEN64`, `ZTELL64`, `ZSEEK64`, `ZREAD64`, `ZWRITE64`, `ZCLOSE64`, `ZERROR64`.

Dependencies:
- `<stdio.h>`, `<stdlib.h>`, `zlib.h`.

Integration role:
- Core ABI boundary between minizip archive logic and the underlying storage backend.

Risks:
- Large-file feature macro definitions are invasive and may interact poorly with build-system-defined flags.
- 32/64-bit dual API is flexible but easy to misuse; callers must provide consistent callback sets.
- `#define _FILE_OFFSET_BIT 64` looks suspicious; common convention is `_FILE_OFFSET_BITS`.

Study notes:
- Understanding this header is necessary before reading `ioapi.c`, `iowin32.c`, `zip.c`, or `unzip.c`.
- The mixed 64/32 structure is an internal compatibility bridge, not just a public convenience.
