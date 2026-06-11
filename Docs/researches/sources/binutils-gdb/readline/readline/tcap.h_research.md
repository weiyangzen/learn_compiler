# Research: sources/binutils-gdb/readline/readline/tcap.h

Source group: `group-000591-f544ba1c0c86`
Grouped report: `Docs/researches/groups/group-000591-f544ba1c0c86_research.md`

## `sources/binutils-gdb/readline/readline/tcap.h`
- Purpose: abstraction header for termcap APIs and globals across systems with native termcap, ncurses termcap, or no suitable header.
- Important symbols: declarations for `tgetent`, `tgetflag`, `tgetnum`, `tgetstr`, `tputs`, `tgoto`, and globals `PC`, `UP`, `BC`, `ospeed`.
- Dependencies: `config.h`; may include `rltty.h` on Linux to satisfy `speed_t` ordering when using `<termcap.h>`.
- Integration role: gives Readline terminal/display code a stable interface to terminal capability lookup and cursor control.
- Risks: fallback declarations assume classic termcap ABI; header-order workaround around `PC` and `speed_t` shows platform fragility.
- Study notes: small but ABI-relevant because downstream link requirements depend on whichever termcap-compatible library satisfies these symbols.
