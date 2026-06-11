# Research: sources/binutils-gdb/gnulib/import/mbtowc-lock.h

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/mbtowc-lock.h`
Defines `mbtowc_unlocked` and `mbtowc_with_lock`, selecting no lock, Windows critical sections, POSIX mutexes with optional weak-symbol detection, or C11 `mtx_t` based on configuration. It also resets libc `mbtowc`’s hidden internal state via `mbtowc(NULL, NULL, 0)` before each real conversion, which is essential to make the wrapped primitive usable. Study note: this header encodes the runtime decision of whether libpthread is actually in use, not just whether it was available at build time.
