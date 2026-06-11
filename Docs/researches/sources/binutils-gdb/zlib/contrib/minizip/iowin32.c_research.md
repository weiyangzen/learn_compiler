# Research: sources/binutils-gdb/zlib/contrib/minizip/iowin32.c

Source group: `group-000669-bbdbce75d156`
Grouped report: `Docs/researches/groups/group-000669-bbdbce75d156_research.md`

## `sources/binutils-gdb/zlib/contrib/minizip/iowin32.c`
Purpose: Windows-specific file-function backend using Win32 handles instead of stdio, including 64-bit seek/tell support and ANSI/Unicode entry points.

Important symbols/configuration:
- `WIN32FILE_IOWIN` stores `HANDLE hf` and last error.
- `win32_translate_open_mode()` maps minizip open flags to Win32 access/disposition/share flags.
- `win32_open64_file_func`, `win32_open64_file_funcA`, `win32_open64_file_funcW`, and `win32_open_file_func`.
- `MySetFilePointerEx()` abstracts 64-bit seeking for APIs/toolchains without direct `SetFilePointerEx`.
- `fill_win32_filefunc*()` populates callback tables.

Dependencies:
- `windows.h`, Win32 file APIs, `ioapi.h`, `zlib.h`.

Integration role:
- Native Windows IO backend used by the demo tools and available to library consumers needing wide-path or handle-based access.

Risks:
- Several locals like `mode_fopen` are unused noise.
- Error handling stores only last Win32 error code; no richer translation.
- Unicode/ANSI behavior depends on which fill function the caller chooses.
- Uses heap allocation per opened stream wrapper.

Study notes:
- The WinRT detection path switches to `CreateFile2`; otherwise classic Win32 APIs are used.
- `fill_win32_filefunc64A()` is what the CLI demos use for explicit ANSI filename handling.
