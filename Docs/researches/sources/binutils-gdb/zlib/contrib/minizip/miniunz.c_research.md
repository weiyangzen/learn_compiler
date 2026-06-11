# Research: sources/binutils-gdb/zlib/contrib/minizip/miniunz.c

Source group: `group-000669-bbdbce75d156`
Grouped report: `Docs/researches/groups/group-000669-bbdbce75d156_research.md`

## `sources/binutils-gdb/zlib/contrib/minizip/miniunz.c`
Purpose: command-line unzip demo utility built on `unzip.c`.

Important symbols/configuration:
- CLI flags: `-e`, `-x`, `-v`, `-l`, `-o`, `-p password`, `-d extractdir`.
- Large-file `FOPEN_FUNC`/`FTELLO_FUNC`/`FSEEKO_FUNC` portability macros duplicated locally.
- Uses `USEWIN32IOAPI` on Windows and opens archives with `unzOpen2_64()` plus `fill_win32_filefunc64A()`.
- Core helpers: `change_file_date`, `mymkdir`, `makedir`, `do_list`, `do_extract_currentfile`, `do_extract`, `do_extract_onefile`.

Dependencies:
- `unzip.h`, stdio/libc, optional Win32 IO backend, filesystem APIs, zlib unzip API.

Integration role:
- Demo client and informal reference implementation for archive listing and extraction.

Risks:
- Path sanitization is weak: it strips leading `.` and `/` and heuristically looks for `".."`, but still trusts embedded relative components and unusual path forms.
- Prompts use `scanf("%1s", ...)`, making batch/non-interactive use awkward.
- Fixed-size filename buffers (`256`) can truncate displayed or opened paths.
- Passwords passed on the command line are exposed to process listings.

Study notes:
- Extraction logic demonstrates how `unzOpenCurrentFilePassword()`, `unzReadCurrentFile()`, and `unzCloseCurrentFile()` fit together.
- The file includes rudimentary timestamp restoration across platforms.
