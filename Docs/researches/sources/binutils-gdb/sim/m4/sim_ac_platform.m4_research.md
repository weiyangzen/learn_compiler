# Research: sources/binutils-gdb/sim/m4/sim_ac_platform.m4

Source group: `group-000627-2b83c34b00da`
Grouped report: `Docs/researches/groups/group-000627-2b83c34b00da_research.md`

## `sources/binutils-gdb/sim/m4/sim_ac_platform.m4`
- Purpose: defines `SIM_AC_PLATFORM`, the main platform-probing macro for simulator builds.
- Important symbols/config: bulk `AC_CHECK_HEADERS_ONCE` and `AC_CHECK_FUNCS_ONCE`, `AC_CHECK_MEMBERS` on `struct stat`, `AC_CHECK_TYPES`, `AC_CHECK_SIZEOF([void *])`, System V semaphore/shared-memory probes, termio/termios feature defines, `SDL_CFLAGS`, `TERMCAP_LIB`, `READLINE_LIB`, `READLINE_CFLAGS`, `HAVE_DECL_GETOPT`.
- Dependencies: autoconf, libtool (`LT_INIT`), pkg-config (`PKG_CHECK_MODULES`), target libraries (`socket`, `nsl`, `m`, `dl`, termcap-family, readline), and gnulib assumptions called out in comments.
- Integration role: centralizes portability defines and library discovery for simulator device code, console support, optional SDL support, and host OS quirks.
- Risks: several “supported” checks are compile-time only, not runtime/link-time guarantees; SDL detection intentionally drops `SDL_LIBS` because libs are `dlopen`ed, so consumers must respect that convention; readline fallback is hard-fail if no in-tree build and no system library.
- Study notes: Cygwin gets `-luser32` appended to termcap libs; in-tree `../readline` is preferred over system readline; Solaris and MinGW warning-related exceptions are handled elsewhere, not here.
