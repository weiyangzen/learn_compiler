# Research: sources/binutils-gdb/readline/readline/rlprivate.h

Source group: `group-000591-f544ba1c0c86`
Grouped report: `Docs/researches/groups/group-000591-f544ba1c0c86_research.md`

## `sources/binutils-gdb/readline/readline/rlprivate.h`
- Purpose: internal-only global declarations, structs, macros, and private function prototypes shared across Readline source files.
- Important symbols: `RL_CHECK_SIGNALS`, search context `_rl_search_cxt`, queued-command struct `_rl_cmd`, callback key-sequence context `_rl_keyseq_cxt`, vi motion context `_rl_vimotion_cxt`, large catalog of `_rl_*` functions/variables.
- Dependencies: includes `rlconf.h`, `rlstdc.h`, `posixjmp.h`, `rlmbutil.h`; assumes `readline.h` and `history.h` may already be in scope for some types.
- Integration role: this is the real cross-module contract for the implementation. `readline.c`, `search.c`, `rltty.c`, `signals.c`, display/input/completion code all communicate through this header.
- Risks: extremely high coupling through global state; internal ABI is sprawling and not encapsulated; many conditionally-declared symbols depend on compile flags, making partial builds sensitive.
- Study notes: best map for understanding subsystem boundaries and which `.c` file owns which `_rl_*` symbol.
