# Research: sources/binutils-gdb/libbacktrace/configure.ac

Source group: `group-000509-61a3819f1b97`
Grouped report: `Docs/researches/groups/group-000509-61a3819f1b97_research.md`

## `sources/binutils-gdb/libbacktrace/configure.ac`

- Purpose: Autoconf entrypoint for `libbacktrace`. It decides which implementation objects to build, which platform/features are available, and emits `Makefile`, `config.h`, `backtrace-supported.h`, and `install-debuginfo-for-buildid.sh`.
- Important configuration knobs:
  - `with_target_subdir` switches into GCC-target-library mode and changes many probes from runtime/link checks to assumptions or header-only checks.
  - `BACKTRACE_FILE` selects unwind-capable vs `nounwind` objects.
  - `FORMAT_FILE` selects object-format reader: `elf.lo`, `macho.lo`, `pecoff.lo`, `xcoff.lo`, or `unknown.lo`.
  - `VIEW_FILE`/`ALLOC_FILE` choose `mmap`-based vs `read`/`malloc`-based file access.
  - Exported feature vars include `BACKTRACE_SUPPORTED`, `BACKTRACE_SUPPORTS_DATA`, `BACKTRACE_SUPPORTS_THREADS`, `BACKTRACE_USES_MALLOC`, `EXTRA_FLAGS`, `WARN_FLAGS`, `PIC_FLAG`, `CET_FLAGS`, `CET_HOST_FLAGS`.
- Dependencies/probes: compiler/linker support for `-funwind-tables`, `-frandom-seed`, `-pthread`, `-gdwarf-5`, `--build-id`, compressed debug sections; headers/functions such as `unwind.h`, `mmap`, `dl_iterate_phdr`, `loadquery`, `fcntl`, `getexecname`, `clock_gettime`; tools such as `awk`, `dwz`, `objcopy`, `readelf`, `dsymutil`, `nm`, `xz`, `comm`; optional libs `z`, `zstd`, `lzma`.
- Integration role: this file is the build-time switchboard for the DWARF/backtrace backend. Its format and feature detection directly control which low-level readers and test capabilities exist in the final library.
- Risks:
  - Cross/target builds intentionally skip many executable tests, so capability detection can be optimistic.
  - The `_Unwind_GetIPInfo` probe saves `CFLAGS` to `ac_save_CFFLAGS` but restores from `ac_save_CFLAGS`; that visible name mismatch risks clobbering `CFLAGS`.
  - Several paths rely on tool `--help` text or header grep checks rather than stricter feature validation.
- Study notes: the most important mental model is “build chooses backend.” First it decides unwind support, then binary format, then memory-mapped I/O, then optional compression/debuglink/test features.
