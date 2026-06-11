# Research: sources/binutils-gdb/gold/fileread.cc

Source group: `group-000433-f77ceb51cc3d`
Grouped report: `Docs/researches/groups/group-000433-f77ceb51cc3d_research.md`

## `sources/binutils-gdb/gold/fileread.cc`
- Purpose: core file I/O layer for gold. It opens inputs, manages cached/mmapped views, supports aligned subviews for archive members, batched reads via `readv`, dependency-file emission, and `Input_file` search/open logic.
- Important symbols/configuration: `HAVE_MMAP`, `HAVE_READV`, `HAVE_STAT_ST_MTIM`; runtime options `map_whole_files()`, `keep_files_mapped()`, `stats()`, `threads()`, `is_static()`, `format_enum()`. Static counters track mapped-byte stats and `files_read`.
- Key classes/functions: `get_mtime`, `File_read::open/reopen_descriptor/release/lock/unlock`, `find_view`, `make_view`, `find_or_make_view`, `read_multiple`, `clear_views`, `write_dependency_file`; `Input_file::find_file/open/open_binary`.
- Dependencies: POSIX I/O (`pread`, `lseek`, `readv`, `mmap`, `stat`), descriptor helpers (`open_descriptor`, `release_descriptor`), threading helpers (`Lock`, `Initialize_lock`, `Hold_optional_lock`), global `parameters`, `Binary_to_elf`, `Dirsearch`, `Task`.
- Integration role: this is the linker’s shared abstraction for reading ELF files, archives, scripts converted to in-memory buffers, and `--format binary` inputs converted into synthetic ELF.
- Risks: view lifetime is subtle; `File_view` destruction requires the underlying `File_read` still be locked. `saved_views_` exists to defer deletion of replaced but still-locked views. Global `files_read` is only lock-protected when stats/options allow initialization. `write_dependency_file` does not check `fopen` failure in visible code.
- Study notes: alignment handling is implemented by prepending zero bytes (`byteshift`) so consumers can treat archive-member data as naturally aligned without copying entire files unnecessarily.
