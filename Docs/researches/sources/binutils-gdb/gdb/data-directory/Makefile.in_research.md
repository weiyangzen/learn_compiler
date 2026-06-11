# Research: sources/binutils-gdb/gdb/data-directory/Makefile.in

Source group: `group-000295-61e662afa730`
Grouped report: `Docs/researches/groups/group-000295-61e662afa730_research.md`

## `sources/binutils-gdb/gdb/data-directory/Makefile.in`
Purpose: builds and installs the staged GDB data directory: syscall XML descriptions, Python library files, Guile library/compiled `.go` files, and system gdbinit scripts. Important configuration symbols are `@...@` substitutions (`srcdir`, `GDB_DATADIR`, `XSLTPROC`, `GUILD`, feature toggles), sorted file lists (`GEN_SYSCALLS_FILES`, `PYTHON_FILE_LIST`, `GUILE_SOURCE_FILES`, `SYSTEM_GDBINIT_FILES`), and stamp targets (`stamp-syscalls`, `stamp-python`, `stamp-guile`, `stamp-system-gdbinit`). Dependencies are shell utilities, install-sh, XSLT for generated syscall XML, and Guile `guild compile`; `disable-implicit-rules.mk` is included to keep make deterministic/fast. Integration role: packaging/build glue for runtime resources consumed by GDB features after installation. Risks/study notes: generated XML cleanup only touches maintainer-generated syscall files; feature-gated lists can silently become empty; Guile compilation happens inside the staged directory and will fail the build on compiler errors.
