# Research: sources/binutils-gdb/readline/readline/readline.h

Source group: `group-000591-f544ba1c0c86`
Grouped report: `Docs/researches/groups/group-000591-f544ba1c0c86_research.md`

## `sources/binutils-gdb/readline/readline/readline.h`
- Purpose: primary public API header for applications embedding Readline.
- Important symbols: exported command prototypes, key binding APIs, completion APIs, tty/signal functions, public globals, `READERR`, prompt ignore markers, state-bit definitions, and `struct readline_state`.
- Dependencies: includes `rlstdc.h`, `rltypedefs.h`, `keymaps.h`, `tilde.h`; path switches between local includes and installed `<readline/...>` includes based on `READLINE_LIBRARY`.
- Integration role: defines the application-facing ABI surface shared by all Readline objects and users; `readline.c` implements many symbols declared here, while other compilation units fill in editing, completion, display, tty, and signal functions.
- Risks: public exposure of many mutable globals couples callers to internal state; `struct readline_state` embeds raw pointers and a fixed `reserved[64]`, so size/layout matter for ABI; state bitmask macros assume a single global engine instance.
- Study notes: header version constants say 8.2, which should be checked against library object versioning and `readline.c`; useful map for subsystem boundaries because symbols are grouped by command category.
