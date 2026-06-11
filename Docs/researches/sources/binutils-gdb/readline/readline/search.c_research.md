# Research: sources/binutils-gdb/readline/readline/search.c

Source group: `group-000591-f544ba1c0c86`
Grouped report: `Docs/researches/groups/group-000591-f544ba1c0c86_research.md`

## `sources/binutils-gdb/readline/readline/search.c`
- Purpose: non-incremental history search implementation for emacs and vi modes.
- Important symbols: `_rl_nscxt`, `noninc_search_string`, `_rl_history_search_pos`; public commands `rl_noninc_forward_search`, `rl_noninc_reverse_search`, `rl_noninc_*_again`, `rl_history_search_forward/backward`, `rl_history_substr_search_forward/backward`.
- Dependencies: `readline.h`, `history.h`, `histlib.h`, `rlprivate.h`, `rlmbutil.h`, `xmalloc.h`; relies on many history library functions such as `where_history`, `history_set_pos`, `history_search`, `_hs_history_patsearch`.
- Integration role: reuses the active line buffer as temporary search-input state, then swaps matched history entries into the editable buffer and optionally activates the mark over the match.
- Risks: heavy state mutation around saved lines and undo lists; shares globals like `_rl_saved_line_for_history` and `rl_undo_list`, so correctness depends on careful lifecycle management; vi pattern mode changes semantics with `SF_PATTERN`.
- Study notes: `make_history_line_current` is central to how matched history becomes editable text; `_rl_nsearch_init` and `_rl_nsearch_dispatch` show how search reuses standard editing primitives for input.
