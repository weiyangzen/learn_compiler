## `sources/binutils-gdb/gdb/configure` (chunk)

Purpose: this chunk is the main feature-detection and build-shaping part of GDB’s generated `configure` script. It probes host libraries, headers, compiler/runtime behavior, and optional subsystems, then emits `confdefs.h` macros plus make/config substitutions such as `CONFIG_OBS`, `CONFIG_SRCS`, `LIBS`, `CPPFLAGS`, and `ac_config_files`.

Important symbols/configuration:
- Character-set support:
  - Validates `iconv` beyond linkability, including platform bug probes, then defines `HAVE_ICONV`, `ICONV_CONST`, `ICONV_BIN`, `ICONV_BIN_RELOCATABLE`.
- TUI / terminal stack:
  - Searches for `waddstr` and `tgetent`, sets `HAVE_LIBCURSES`, may append `stub-termcap.o`, and gates `enable_tui`.
- Readline:
  - `--with-system-readline` requires `readline/readline.h` and `RL_VERSION_MAJOR >= 7`; otherwise uses in-tree readline variables like `READLINE`, `READLINE_CFLAGS`.
- JIT reader:
  - Computes integer type sizes to choose `TARGET_PTR`, then registers `jit-reader.h:jit-reader.in`.
  - Defines relocatable `JIT_READER_DIR`.
- Optional language / parser support:
  - Expat: builds `LIBEXPAT` / `INCEXPAT`, defines `HAVE_LIBEXPAT`, `HAVE_XML_STOPPARSER`.
  - Python: resolves interpreter or prefix, runs `python/python-config.py`, defines `HAVE_PYTHON`, `WITH_PYTHON_PATH`, `WITH_PYTHON_LIBDIR`, `Py_LIMITED_API` when enabled.
  - Guile: uses `pkg-config`, `guild`, and `support.scm` compile test; defines `HAVE_GUILE`.
- Optional tooling/features:
  - `HAVE_COMPILE` for compile support, `HAVE_SOURCE_HIGHLIGHT`, `HAVE_LIBLZMA`, `HAVE_LIBBACKTRACE`, `ENABLE_LIBCTF`, `GDB_SELF_TEST`.
- ABI/platform feature macros:
  - `PTRACE_TYPE_RET`, `PTRACE_TYPE_ARG{1,3,4,5}`, `SETPGRP_VOID`, `WORDS_BIGENDIAN`, `PRINTF_HAS_DECFLOAT`, `PRINTF_HAS_LONG_DOUBLE`, `SCANF_HAS_LONG_DOUBLE`, `HAVE_ELF`, `WITH_PPC_SIM`, `GDB_HOST_*_FORMAT`, `GDBINIT`, `GDBEARLYINIT`, `TARGET_SYSTEM_ROOT`, `SYSTEM_GDBINIT*`.

Dependencies visible in this chunk:
- System libs/APIs: `iconv`, curses/ncurses, termcap/tinfo, `dlopen`/`libdl`, `termios`, `ptrace`, `execinfo`, X11.
- Optional third-party/runtime deps: Expat, Python 3.4+ for embedding, Python 3.14+ for limited API mode, Guile (`guile-3.0`/`2.2`), source-highlight via `pkg-config`, liblzma, Tcl/Tk for gdbtk.
- In-tree dependencies and generated artifacts: `python/python-config.py`, `guile/lib/gdb/support.scm`, `jit-reader.in`, `proc-service.list`, `configure.nat`, `gcore-1.in`, `gstack-1.in`, `contrib/gdb-add-index.sh`, `../libbacktrace`, `../libctf`, BFD headers/libraries.

Integration role:
- This chunk decides which GDB subsystems are compiled by mutating `CONFIG_OBS`, `CONFIG_SRCS`, `CONFIG_DEPS`, `CONFIG_INSTALL`, `ENABLE_CFLAGS`, and format-specific source lists.
- It bridges host capability detection to downstream C/C++ compilation through `confdefs.h`, especially for portability-sensitive code paths like ptrace ABI, endian handling, terminal I/O, Python/Guile embedding, and supported binary file formats.
- It also prepares `config.status` generation and the eventual output files/links used by the build.

Risks:
- This is generated Autoconf shell; edits here are fragile and likely belong in `configure.ac`/m4 inputs instead.
- Many checks are runtime `try_run`; cross-compiling forces fallbacks that may disable features or choose conservative defaults.
- Python/Guile/Tcl/Tk detection has many path-sensitive branches and can fail due to mismatched host/build interpreters or config scripts.
- Source-highlight explicitly guards against libstdc++ dual-ABI mismatch; similar ABI drift risks exist for other optional shared libs.
- BFD feature probing temporarily rewrites `CC`, `CFLAGS`, `LDFLAGS`, and `LIBS`; local environment contamination or unexpected user flags can affect outcomes.
- The chunk contains duplicated generic library-discovery logic for expat/lzma, which is hard to audit manually.

Study notes:
- Read this as generated control flow, not hand-maintained logic. The high-value outputs are the macros and build variables it emits.
- The most GDB-specific probes here are for ptrace signature discovery, JIT reader type sizing, Python/Guile embedding, BFD ELF/Mach-O support, simulator gating, and debug-format-related optional libs.
- For repository research, map any `HAVE_*`/`WITH_*`/`PTRACE_TYPE_*` macro you encounter in C/C++ sources back to this configure logic.
