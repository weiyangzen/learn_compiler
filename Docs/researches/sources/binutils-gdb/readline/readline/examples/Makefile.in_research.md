# Research: sources/binutils-gdb/readline/readline/examples/Makefile.in

Source group: `group-000588-8b0628fb2990`
Grouped report: `Docs/researches/groups/group-000588-8b0628fb2990_research.md`

## `sources/binutils-gdb/readline/readline/examples/Makefile.in`
Purpose: autotools-style build/install recipe for Readline example programs.

Important symbols/configuration:
- Uses substituted configure variables: `@CC@`, `@CFLAGS@`, `@LDFLAGS@`, `@TERMCAP_LIB@`, `@BUILD_DIR@`, `@EXEEXT@`, `@OBJEXT@`.
- `LOCAL_CFLAGS` defines `READLINE_LIBRARY` and embeds `RL_LIBRARY_VERSION`.
- `READLINE_LIB=../libreadline.a`, `HISTORY_LIB=../libhistory.a`.
- `asan` target adds address-sanitizer flags.
- `install` copies example source files, not binaries, into `$(datadir)/readline`.

Dependencies:
- Builds examples against local static libraries in the parent directory plus terminal library.
- `rlptytest` additionally links `$(LIBUTIL)`.

Integration role:
- Documents which examples are first-class (`EXECUTABLES`) versus extra (`OTHEREXE`).
- Useful as a map from source files to library dependencies.

Risks:
- `histexamp`, `hist_erasedups`, and `hist_purgecmd` link with `-lhistory` literally instead of `$(HISTORY_LIB)`, so successful linking depends on library search path behavior.
- `SOURCES` includes files that are installed but not built here (`excallback.c`, `manexamp.c`, `rl-fgets.c`).
- Example build behavior is configuration-sensitive because many flags are substituted.

Study notes:
- Good reference for which examples are intended to compile in-tree.
- The `asan` target is the only visible built-in verification aid.
