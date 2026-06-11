# Research: sources/binutils-gdb/readline/readline/configure.ac

Source group: `group-000587-b514d7c89c20`
Grouped report: `Docs/researches/groups/group-000587-b514d7c89c20_research.md`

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
