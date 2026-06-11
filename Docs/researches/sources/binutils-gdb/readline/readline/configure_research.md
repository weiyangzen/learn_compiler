# Research: sources/binutils-gdb/readline/readline/configure

Source group: `group-000587-b514d7c89c20`
Grouped report: `Docs/researches/groups/group-000587-b514d7c89c20_research.md`

## `sources/binutils-gdb/readline/readline/configure`
Purpose: generated Autoconf entrypoint that probes the host/build environment, decides feature availability, and emits `config.h`, `Makefile`, `doc/Makefile`, `examples/Makefile`, `shlib/Makefile`, `readline.pc`, `history.pc`, and `stamp-h` via `config.status`.

Important symbols/configuration:
- Package/version identity is hardcoded as `readline 8.1`; `LIBVERSION=8.2` drives shared-library version fields like `SHLIB_MAJOR`/`SHLIB_MINOR`.
- User-facing options parsed here include `--with-curses`, `--with-shared-termcap-library`, `--enable-multibyte`, `--enable-static`, `--enable-install-examples`, `--enable-bracketed-paste-default`, and `--enable-largefile`.
- Build outputs are controlled through substituted vars such as `TERMCAP_LIB`, `TERMCAP_PKG_CONFIG_LIB`, `BRACKETED_PASTE`, `CROSS_COMPILE`, `STATIC_TARGET`, `SHARED_TARGET`, `EXAMPLES_INSTALL_TARGET`, `BUILD_DIR`, `SHOBJ_*`, and `SHLIB_*`.
- Configuration headers are produced by accumulating `#define`s in `confdefs.h`, including portability toggles like `NO_MULTIBYTE_SUPPORT`, `HAVE_POSIX_SIGNALS`, `HAVE_POSIX_SIGSETJMP`, `WCWIDTH_BROKEN`, `_FILE_OFFSET_BITS`, and fallback type definitions.

Dependencies:
- External helper scripts in `../..`: `config.guess`, `config.sub`, and an install helper (`install-sh`/`install.sh`/`shtool`).
- Readline-local helpers and data: `${srcdir}/support/shobj-conf` and `${srcdir}/cross-build/*.cache`.
- Toolchain/tools: `CC`, `CPP`, `AR`, `RANLIB`, `grep`, `egrep`, `make`, shell support good enough for Autoconf’s generated logic.
- System libraries/headers: termcap/curses variants, large-file APIs, signal APIs, wide-char/multibyte APIs, and many libc feature probes.

Integration role:
- This is the concrete build ABI-selection layer for the vendored readline subtree inside `binutils-gdb`.
- It determines which system interfaces readline compiles against, which fallback objects from `LIBOBJS` are needed, and how static/shared artifacts should be built and linked.

Risks:
- It is generated code; manual edits are fragile and will be overwritten by regenerating from `configure.ac`.
- Cross-compilation support is narrow and partly cache-file driven; unsupported hosts only get a warning and may silently miss accurate runtime feature results.
- Several probes are runtime tests (`strcoll`, `wcwidth`, signal behavior, `sigsetjmp`), so results depend on execution environment and locale availability.
- Termcap/curses selection is heuristic and can affect ABI/link behavior, especially around `-ltinfo`, `-lncurses`, or shared-library linkage.
- Visible metadata suggests generation drift is possible: the generated script header/copyright text is older than the source `.ac` comments.

Study notes:
- For intent, read `configure.ac`; for exact emitted behavior, read this file around `TERMCAP_LIB`, `BASH_CHECK_MULTIBYTE` expansions, and `config.status` generation.
- When debugging build issues, `config.log` and the final substituted vars here are the highest-signal artifacts.
