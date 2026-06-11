# Research: sources/binutils-gdb/readline/readline/examples/fileman.c

Source group: `group-000588-8b0628fb2990`
Grouped report: `Docs/researches/groups/group-000588-8b0628fb2990_research.md`

## `sources/binutils-gdb/readline/readline/examples/fileman.c`
Purpose: small interactive shell showing readline history/completion integration around simple file-management commands.

Important symbols/configuration:
- `COMMAND` table maps command names to `rl_icpfunc_t *func` and docs.
- Readline setup: `rl_readline_name = "FileMan"` and `rl_attempted_completion_function = fileman_completion`.
- Completion path: `fileman_completion` -> `rl_completion_matches` -> `command_generator`.
- Command execution path: `execute_line` -> `find_command` -> concrete `com_*` function.

Dependencies:
- Readline and history APIs.
- Standard filesystem/process APIs: `stat`, `chdir`, `getcwd`, `system`.
- Uses `xmalloc` and `PARAMS` compatibility macros from Readline headers.

Integration role:
- Demonstrates command completion, history insertion, and command dispatch on top of `readline`.
- Serves as a tutorial for custom completers and simple REPL structure.

Risks:
- `com_list` and `com_view` shell out with `sprintf(syscom, ...)` and unsanitized user input.
- `syscom[1024]` can overflow on long arguments.
- `com_help` dereferences `*arg`; callers currently pass a non-null pointer, but the contract is loose.
- `remove_history` ownership patterns are not relevant here, but commands manipulating files are intentionally stubbed as “too dangerous”.

Study notes:
- Best file here for studying minimal completion integration.
- `stripwhite` and `execute_line` show the pre-`readline` parsing style used across older examples.
