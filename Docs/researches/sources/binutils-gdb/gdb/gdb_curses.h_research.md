# Research: sources/binutils-gdb/gdb/gdb_curses.h

Source group: `group-000308-9a83e6627b30`
Grouped report: `Docs/researches/groups/group-000308-9a83e6627b30_research.md`

## `sources/binutils-gdb/gdb/gdb_curses.h`
- Purpose: portability wrapper around curses/term headers.
- Important symbols/configuration: undefines MinGW `MOUSE_MOVED` and `KEY_EVENT` conflicts; defines `NOMACROS`/`NCURSES_NOMACROS` to suppress problematic macros like `clear`; conditionally includes the best available curses header and optionally `term.h`; provides `extern "C" int tgetnum(const char *)` when no termcap header exists.
- Dependencies: configure-time `HAVE_*` feature macros and platform header behavior.
- Integration role: single include point for TUI/terminal code to avoid platform-specific preprocessor clutter.
- Risks: correctness depends on configure probes matching the actual system headers. Macro undefines are targeted workarounds and may need expansion on new platforms.
- Study notes: this file exists to contain platform damage from legacy curses/Windows headers.
