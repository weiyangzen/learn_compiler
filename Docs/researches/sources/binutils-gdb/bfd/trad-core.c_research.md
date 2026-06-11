# Research: sources/binutils-gdb/bfd/trad-core.c

Source group: `group-000150-3cbcc062b091`
Grouped report: `Docs/researches/groups/group-000150-3cbcc062b091_research.md`

## `sources/binutils-gdb/bfd/trad-core.c`
- Purpose: BFD backend for traditional Unix core files built from a `struct user` plus raw data/stack pages.
- Important symbols: `struct trad_core_struct`, `trad_unix_core_file_p`, `trad_unix_core_file_failing_command`, `trad_unix_core_file_failing_signal`, `core_trad_vec`; helper macros `core_upage`, `core_datasec`, `core_stacksec`, `core_regsec`.
- Dependencies: depends on host `struct user`, page-size macros (`NBPG`, `UPAGES`), optional target-specific macros like `TRAD_CORE_USER_OFFSET`, `TRAD_CORE_DSIZE_INCLUDES_TSIZE`, `HOST_*_START_ADDR`, and `TRAD_UNIX_CORE_FILE_FAILING_SIGNAL`. Includes `libaout.h` before `<sys/user.h>`.
- Integration role: probes whether an input is a traditional core file, validates file size against page counts, then synthesizes `.stack`, `.data`, and `.reg` sections so debuggers/tools can inspect dumped process state.
- Risks: strongly host- and macro-dependent; backend stores `u_ar0` indirectly by setting `.reg` section VMA negative to that pointer value, which is clever but non-obvious; byte-swap accessors are intentionally aborting because this target is not meant for generic endianness conversions.
- Study notes: the key model is “represent core contents as synthetic sections.” The comments around `.reg` are especially important because they explain how GDB is expected to recover register locations despite differing kernel conventions.
