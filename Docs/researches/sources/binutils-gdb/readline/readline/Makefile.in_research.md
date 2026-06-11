# Research: sources/binutils-gdb/readline/readline/Makefile.in

Source group: `group-000585-a612db42dca1`
Grouped report: `Docs/researches/groups/group-000585-a612db42dca1_research.md`

## `sources/binutils-gdb/readline/readline/Makefile.in`
Purpose: template makefile for building the actual readline and history static/shared libraries, documentation, examples, pkg-config files, and install/uninstall targets.

Important symbols/configuration: `RL_LIBRARY_VERSION=@LIBVERSION@` feeds `-DRL_LIBRARY_VERSION='"$(RL_LIBRARY_VERSION)"'` into `LOCAL_CFLAGS`, which is ABI-relevant because library version info reaches compiled code. `STATIC_LIBS = libreadline.a libhistory.a`; `TARGETS = @STATIC_TARGET@ @SHARED_TARGET@`; `INSTALL_TARGETS = @STATIC_INSTALL_TARGET@ @SHARED_INSTALL_TARGET@`; `TERMCAP_LIB=@TERMCAP_LIB@` controls terminal capability linkage. `BUILD_DIR=@BUILD_DIR@` and `${BUILD_DIR}/config.h` are referenced throughout header dependencies. `HISTOBJ`, `TILDEOBJ`, `COLORSOBJ`, and `OBJECTS` define archive composition. `CREATED_MAKEFILES`, `CREATED_CONFIGURE`, and `CREATED_TAGS` drive cleanup.

Dependencies: source list spans core editing/history/multibyte/color parsing modules; external toolchain vars are substituted by configure (`CC`, `AR`, `RANLIB`, `CPPFLAGS`, `CFLAGS`, `INSTALL*`). It recurses into `doc`, `examples`, and `shlib`; builds example binary `readline` using `$(top_srcdir)/examples/rl.c`; installs pkg-config metadata `readline.pc` and `history.pc`.

Integration role: this is the central build recipe for the vendored readline library. It defines both archive contents and cross-directory orchestration, and exposes the knobs that the subdir configure script fills in for platform-specific behavior.

Risks: `install:` is intentionally overridden to no-op in the “GDB LOCAL” block, so normal `make install` does not install readline and that can surprise packagers; dependency lists are manually maintained and large, so stale header/source edges are possible; recursive doc/example/shlib calls often use leading `-`, which suppresses failures; shared-library behavior is largely delegated to `shlib/`, so a full ABI picture requires that directory too.

Study notes: for build/ABI research, inspect `LOCAL_CFLAGS`, `TERMCAP_LIB`, `TARGETS`, `OBJECTS`, and the install overrides first. The dependency footer is also useful as a map of module-to-header coupling, especially around `${BUILD_DIR}/config.h`, `rlprivate.h`, `xmalloc.h`, and `rlmbutil.h`.
