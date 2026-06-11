# Research: sources/binutils-gdb/readline/readline/readline.c

Source group: `group-000591-f544ba1c0c86`
Grouped report: `Docs/researches/groups/group-000591-f544ba1c0c86_research.md`

## `sources/binutils-gdb/readline/readline/readline.c`
- Purpose: core top-level Readline runtime for prompt setup, line-read lifecycle, key dispatch, initialization, and state save/restore.
- Important symbols: public globals like `rl_library_version`, `rl_readline_version`, `rl_editing_mode`, `rl_line_buffer`, `rl_point`, `rl_done`; main entrypoints `readline`, `rl_set_prompt`, `rl_initialize`, `_rl_dispatch`, `_rl_dispatch_subseq`, `rl_save_state`, `rl_restore_state`.
- Dependencies: pulls in `readline.h`, `history.h`, `rlprivate.h`, `rlshell.h`, `xmalloc.h`, plus config/platform headers; many behaviors are compile-time gated by `VI_MODE`, `READLINE_CALLBACKS`, `HANDLE_SIGNALS`, `COLOR_SUPPORT`.
- Integration role: orchestrates terminal prep/deprep, signal setup/clear, hook invocation, history interaction, redisplay, multi-key sequence parsing, and macro/keymap execution. Other modules provide the actual editing commands, display, tty, terminal, signals, completion, and history primitives used here.
- Risks: visible version skew: this file defaults to `RL_LIBRARY_VERSION "8.1"` and `RL_READLINE_VERSION 0x0801`, while `readline.h` advertises 8.2; key dispatch is heavily stateful and relies on shared globals, so reentrancy/thread-safety is poor; callback and normal paths share machinery with subtle state branches; `rl_restore_state` restores raw pointers, so callers must preserve object lifetimes exactly.
- Study notes: `_rl_dispatch_subseq` and `_rl_subseq_result` are the key sequence engine; `readline_internal_setup/teardown` bound the interactive session; `readline_initialize_everything` is the once-only bootstrap path.
