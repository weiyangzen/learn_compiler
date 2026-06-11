# Research: sources/binutils-gdb/gnulib/import/openat-priv.h

Source group: `group-000425-adecbd823aec`
Grouped report: `Docs/researches/groups/group-000425-adecbd823aec_research.md`

## `sources/binutils-gdb/gnulib/import/openat-priv.h`
Purpose: private support declarations/macros for openat-style emulation. Important contents are stack-allocation caps (`SAFER_ALLOCA_MAX`, `OPENAT_BUFFER_SIZE`), `/proc` failure classifier `EXPECTED_ERRNO`, `openat_proc_name` prototype, and `at_func2` prototype. Integration role: shared internals across `openat`, `renameat`, `linkat`-style code; risks/study notes: stack-buffer sizing is intentionally conservative and tied to `PATH_MAX`/`_XOPEN_PATH_MAX` if present.
