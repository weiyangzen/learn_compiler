# Research: sources/binutils-gdb/gdb/configure.ac

Source group: `group-000292-b5bfbf687c3e`
Grouped report: `Docs/researches/groups/group-000292-b5bfbf687c3e_research.md`

## `sources/binutils-gdb/gdb/configure.ac`
- Top-level Autoconf driver for GDB subdir configuration. It initializes toolchain/build triplets, emits `config.h`, `jit-reader.h`, several generated scripts/files, and configures the `testsuite` subdir.
- Important knobs and symbols: canonical `build/host/target`; `CONFIG_OBS/CONFIG_SRCS/CONFIG_DEPS` accumulation; feature switches for DWARF, TUI, gdbtk, debuginfod, Python, Guile, source-highlight, simulator, libbacktrace, libctf, liblzma, expat, amd-dbgapi, libunwind-ia64, profiling, binary file formats. It defines many ABI-relevant macros such as `DEFAULT_BFD_ARCH`, `DEFAULT_BFD_VEC`, `DWARF_FORMAT_AVAILABLE`, `HAVE_PYTHON`, `HAVE_GUILE`, `HAVE_ELF`, `TARGET_SYSTEM_ROOT`, `GDBINIT`, `GDBEARLYINIT`.
- Dependencies/integration: heavy use of custom GDB/binutils macros (`GDB_AC_*`, `ACX_*`, `AM_GDB_*`), libtool, pkg-config, BFD config fragments, host/target shell fragments, system headers/libs, Tcl/Tk, Python/Guile, curses, zlib/zstd. Main risk is feature-matrix complexity: many branches depend on target tuples, external tool versions, run/link tests, and relocatable path quoting; cross-build defaults and “all targets” expansion are especially worth tracing.
