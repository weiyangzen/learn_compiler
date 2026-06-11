# Research: sources/binutils-gdb/gdbsupport/configure.ac

Source group: `group-000414-e328016504ee`
Grouped report: `Docs/researches/groups/group-000414-e328016504ee_research.md`

## `sources/binutils-gdb/gdbsupport/configure.ac`
Autoconf entrypoint for `gdbsupport`; it sets canonical build/host/target triples, enables automake/gettext/libiberty/GDB common macros, requires C++17 via `AX_CXX_COMPILE_STDCXX`, and probes key libc/kernel features like `waitpid`, `wait`, `ptrace`, `pipe`/`pipe2`, and `struct user_gcs`. Integration is entirely via generated `config.h` feature macros and `DEVELOPMENT`/`USE_WIN32API`; study it first when platform-specific code elsewhere is gated by `HAVE_*`, and note the dependency on external M4 macros and `../bfd/development.sh`.
