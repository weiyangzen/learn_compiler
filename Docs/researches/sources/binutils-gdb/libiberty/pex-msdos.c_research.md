# Research: sources/binutils-gdb/libiberty/pex-msdos.c

Source group: `group-000524-e0d8c10df1b1`
Grouped report: `Docs/researches/groups/group-000524-e0d8c10df1b1_research.md`

## `sources/binutils-gdb/libiberty/pex-msdos.c`
- Purpose: intended generic MSDOS backend for `pex`, implemented via temporary files and `system()` rather than real process handles or pipes.
- Important symbols/configuration: `struct pex_msdos`, `PEX_MSDOS_FILE_COUNT`, `PEX_MSDOS_FD_OFFSET`, callback table `funcs`, `pex_init`, `pex_msdos_open`, `pex_msdos_exec_child`, `pex_msdos_wait`, `pex_msdos_cleanup`. Pipe support is disabled.
- Dependencies: `pex-common.h`, `safe-ctype.h`, `process.h`, `system`, `fopen`, `remove`, `concat`, `choose_temp_base`, `XNEW/XRESIZEVEC`.
- Integration role: emulates file-descriptor passing by assigning synthetic FD numbers mapped to filenames in `obj->sysdep`, then builds a shell command plus response file for execution.
- Risks: the visible code has multiple apparent defects: duplicate prototype declaration, `pex_init_common(..., funcs)` missing `&`, writes to `ret->files`/`ret->statuses` instead of `((struct pex_msdos*)ret->sysdep)->...`, `fdinex`/`fdindex` mismatch, misspelled `pe_msdos_fdindex`, missing return in `pex_msdos_close`, `temp_base`/`tempbase` inconsistency, `program` vs `executable`, `PEXEXECUTE_SEARCH` naming mismatch, wrong parameter order/signature around `errdes`/`toclose`, and `msdos` vs `ms` in cleanup. As shown, this snippet is not compile-clean.
- Study notes: conceptually it mirrors the DJGPP design of caching statuses in `sysdep`, but the visible implementation looks bit-rotted and is the clearest hotspot for source-level triage.
