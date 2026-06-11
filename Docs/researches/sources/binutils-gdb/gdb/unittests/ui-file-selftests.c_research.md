# Research: sources/binutils-gdb/gdb/unittests/ui-file-selftests.c

Source group: `group-000398-7405ee05b8b4`
Grouped report: `Docs/researches/groups/group-000398-7405ee05b8b4_research.md`

## `sources/binutils-gdb/gdb/unittests/ui-file-selftests.c`
- Purpose: tests escaping behavior of `ui_file::putstr` into `string_file`, including backslash-quoting, custom quote characters, control-character escaping, and `sevenbit_strings`.
- Important symbols: `check_one`, `string_file out`, global `sevenbit_strings`, `make_scoped_restore`.
- Dependencies: `ui-file.h`, `gdbsupport/scoped_restore.h`, `gdbsupport/selftest.h`.
- Integration role: validates GDB’s printable-string escaping rules for UI output streams.
- Risks/study notes: the test toggles global `sevenbit_strings`, so ASCII/non-ASCII escaping policy is part of the observable contract.
