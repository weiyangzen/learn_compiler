# Research: sources/binutils-gdb/readline/readline/complete.c

Source group: `group-000586-7776d4c3576d`
Grouped report: `Docs/researches/groups/group-000586-7776d4c3576d_research.md`

## `sources/binutils-gdb/readline/readline/complete.c`
- Purpose: implements readline’s completion engine, including word-boundary detection, match generation, duplicate filtering, display/paging, filename completion, username completion, and menu completion modes.
- Important symbols: public entry points `rl_complete`, `rl_possible_completions`, `rl_insert_completions`, `rl_complete_internal`, `rl_completion_matches`, `rl_filename_completion_function`, `rl_menu_complete`, `rl_old_menu_complete`; numerous tunables such as `_rl_complete_show_all`, `_rl_match_hidden_files`, `_rl_completion_case_fold`, `rl_completion_query_items`, `rl_filename_completion_desired`, and hook pointers like `rl_attempted_completion_function`.
- Dependencies: heavy integration with readline internals (`rl_line_buffer`, undo, redisplay, signals, state bits), filesystem and directory APIs, password database APIs, multibyte helpers (`rlmbutil.h`), and optional visible-stats/color subsystems.
- Integration role: this is the main completion pipeline. Typical flow is `rl_complete* -> _rl_find_completion_word -> gen_completion_matches -> postprocess_matches -> insert/display`. Application hooks can replace almost every phase.
- Match/display behavior: supports quoted-word completion, filename dequoting/requoting, common-prefix insertion, paging with `--More--`, horizontal or vertical listings, visible stat suffixes, and colorized prefixes/file types.
- Risks: extensive static state makes the subsystem non-reentrant and hard to reason about under nested or asynchronous use; hook ownership conventions are delicate (`rl_filename_rewrite_hook`, completion generators, ignore hooks); signal interruption paths must free partially-built match lists correctly; quoting/dequoting logic is complex and easy to break; directory scanning and extension checks are linear.
- Study notes: start with `rl_complete_internal`, then read `_rl_find_completion_word`, `gen_completion_matches`, `postprocess_matches`, and `rl_filename_completion_function`. Menu completion (`rl_menu_complete`/`rl_old_menu_complete`) keeps its own static cycle state and is worth studying separately.
