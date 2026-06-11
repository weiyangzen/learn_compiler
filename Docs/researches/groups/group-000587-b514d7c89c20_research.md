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

## `sources/binutils-gdb/readline/readline/configure.ac`
Purpose: authoritative Autoconf source for readline’s build configuration policy. It defines options, required probes, portability workarounds, termcap/curses selection, shared-library setup, and the set of generated output files.

Important symbols/configuration:
- `AC_INIT([readline], [8.1], [bug-readline@gnu.org])`, `AC_CONFIG_SRCDIR(readline.h)`, `AC_CONFIG_AUX_DIR(../..)`, and `AC_CONFIG_HEADERS(config.h)` establish package identity and output structure.
- `LIBVERSION=8.2` is maintained separately from the package version and is used for library-versioning logic.
- Option state is stored in shell vars such as `opt_curses`, `opt_shared_termcap_lib`, `opt_multibyte`, `opt_static_libs`, `opt_shared_libs`, `opt_install_examples`, and `opt_bracketed_paste_default`.
- `BRACKETED_PASTE` becomes a compiler define string (`-DBRACKETED_PASTE_DEFAULT=0/1`), and `CROSS_COMPILE` becomes `-DCROSS_COMPILING` for supported cross-cache cases.
- Build/link vars exported with `AC_SUBST` include `MAKE_SHELL`, `AR`, `ARFLAGS`, `LIBVERSION`, `TERMCAP_LIB`, `TERMCAP_PKG_CONFIG_LIB`, `LOCAL_CFLAGS`, `LOCAL_LDFLAGS`, `LOCAL_DEFS`, `BUILD_DIR`, and shared-library vars from `support/shobj-conf`.

Dependencies:
- M4 includes: `../../config/override.m4` and `m4/codeset.m4`.
- A set of custom `BASH_*` macros provides many nonstandard probes: signal model, reinstallable handlers, `sigsetjmp`, `lstat`, `strcoll`, password-entry declarations, terminal ioctls, `sig_atomic_t`, `winsize`, dirent fields, timeval, termcap library discovery, and multibyte support.
- Shared-library configuration delegates to `${srcdir}/support/shobj-conf`.
- Cross builds optionally source cache files under `${srcdir}/cross-build/`.

Integration role:
- This file is the maintainable source of truth from which `configure` is generated.
- It connects generic Autoconf probes with readline-specific policy, especially around terminal library choice, multibyte handling, and library packaging metadata.

Risks:
- The project relies on many custom M4 macros; portability logic is spread across local macro definitions not shown here, so behavior is only partly visible in this file.
- Shared libraries are effectively policy-disabled by default (`opt_shared_libs=no` and the `--enable-shared` line is commented out), so enabling shared builds depends on generated `shobj-conf` outputs rather than a direct public option.
- Cross-compilation handling is explicitly partial: only a few hosts load canned cache results.
- Auto-added compiler flags (`-g`, optional `-O2`, and warning suppressions) can mask warnings or change debugging/perf characteristics when users leave `CFLAGS` unset.

Study notes:
- This is the file to modify if configuration behavior must change; regenerate `configure` afterward.
- The highest-value sections are the option parsing near the top, `BASH_CHECK_LIB_TERMCAP`, `BASH_CHECK_MULTIBYTE`, and the `support/shobj-conf` block, because those control most ABI-sensitive outcomes.
