# Research: sources/binutils-gdb/libiberty/pex-common.h

Source group: `group-000524-e0d8c10df1b1`
Grouped report: `Docs/researches/groups/group-000524-e0d8c10df1b1_research.md`

## `sources/binutils-gdb/libiberty/pex-common.h`
- Purpose: shared interface contract for the portable execution subsystem.
- Important symbols/configuration: `struct pex_obj`, `struct pex_funcs`, file-descriptor constants (`STDIN_FILE_NO`, `STDOUT_FILE_NO`, `STDERR_FILE_NO`), pipe indices (`READ_PORT`, `WRITE_PORT`), and `install_error_msg`.
- Dependencies: `config.h`, `libiberty.h`, `stdio.h`, and optionally `sys/types.h` for `pid_t`.
- Integration role: this header defines the object layout consumed by `pex-common.c` and every platform backend (`pex-unix.c`, `pex-win32.c`, etc.), so it is the structural ABI for libiberty’s process launcher internals.
- Risks: `struct pex_obj` fields are manipulated directly by backend code, so layout changes are cross-file sensitive. Backend callbacks must honor ownership and close semantics exactly as documented or the common layer will leak FDs or mis-handle child lifecycle.
- Study notes: `exec_child` is the most demanding callback: it must implement descriptor installation, optional `PEX_STDERR_TO_STDOUT`, error reporting, and child creation in one platform-specific hook.
