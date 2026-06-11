# Research: sources/binutils-gdb/readline/readline/examples/rl-fgets.c

Source group: `group-000588-8b0628fb2990`
Grouped report: `Docs/researches/groups/group-000588-8b0628fb2990_research.md`

## `sources/binutils-gdb/readline/readline/examples/rl-fgets.c`
Purpose: `LD_PRELOAD` interposer that redirects `fgets(stdin)` to `readline()` and adds configurable command completion/history.

Important symbols/configuration:
- Replaces `fgets` and forwards non-stdin calls to the real libc symbol via `dlsym(REAL_LIBC, "fgets")`.
- Env vars:
  - `FGETS_PROMPT`
  - `FGETS_COMMAND_FILE`
- Internal commands typed at the prompt:
  - `_fgets_reset_`
  - `_fgets_dump_`
  - `_fgets_debug_`
- Completion path: `my_fgets_completion` -> `my_fgets_generator` -> `my_fgets_lookup`.

Dependencies:
- Dynamic loader API `<dlfcn.h>`.
- Readline/history.
- Native `fgets` resolution through `RTLD_NEXT` or fallback handle.

Integration role:
- Adapts existing stdin-driven programs to Readline without source changes, assuming dynamic preloading works on the target platform.

Risks:
- `strcat(s, "\n")` after `strncpy(s, my_fgets_line, n-1)` can overflow or misbehave if the copied string filled the buffer and was not NUL-terminated.
- Global mutable state is process-wide and not thread-safe.
- The loop `for (my_fgets_line = 0; !my_fgets_line; my_fgets_line=readline(prompt)) ;` retries forever on `NULL`, so EOF on stdin does not propagate naturally.
- Does not call a matching Readline signal cleanup path after `rl_set_signals()`.

Study notes:
- Interesting for ABI/tooling research because it changes behavior purely through symbol interposition.
- Command-list caching is lazy and resettable via typed control commands.
