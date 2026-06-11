# Research: sources/binutils-gdb/libiberty/make-temp-file.c

Source group: `group-000523-b11275cd02fa`
Grouped report: `Docs/researches/groups/group-000523-b11275cd02fa_research.md`

## `sources/binutils-gdb/libiberty/make-temp-file.c`
- Purpose: chooses a temp directory and creates unique temporary filenames/files.
- Important symbols/configuration: `choose_tmpdir` memoizes a writable temp directory; `make_temp_file_with_prefix` builds `prefix + "XXXXXX" + suffix` and creates it via `mkstemps`; `make_temp_file` is a thin wrapper.
- Dependencies/integration: relies on `access`, optional `stat`, Windows `GetTempPath`, and libiberty allocators. This is the higher-level consumer of `mkstemps.c`.
- Risks/study notes: on creation failure it prints to `stderr` and aborts, so this is not a soft-failure API. Temp-dir choice is process-global and sticky after first resolution.
