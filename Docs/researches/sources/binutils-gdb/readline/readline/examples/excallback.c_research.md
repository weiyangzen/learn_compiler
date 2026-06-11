# Research: sources/binutils-gdb/readline/readline/examples/excallback.c

Source group: `group-000588-8b0628fb2990`
Grouped report: `Docs/researches/groups/group-000588-8b0628fb2990_research.md`

## `sources/binutils-gdb/readline/readline/examples/excallback.c`
Purpose: demonstrates Readline’s callback/alternate interface, including runtime prompt switching.

Important symbols/configuration:
- `main` installs a callback with `rl_callback_handler_install(get_prompt(), process_line)` and drives input via `select` + `rl_callback_read_char`.
- `change_prompt` is bound with `rl_add_defun(..., CTRL('t'))`.
- Manual terminal tweaking uses `termios`: disables `ICANON`, sets `VTIME=1`.
- Global buffers: `prompt_buf[40]`, `line_buf[256]`.

Dependencies:
- POSIX I/O and terminal APIs: `select`, `termios`, `tcgetattr`, `tcsetattr`, `sleep`.
- Readline callback API and `rl_line_buffer`, `rl_insert_text`, `rl_refresh_line`.

Integration role:
- Example of integrating Readline into an application-controlled event loop instead of blocking `readline()`.
- Also shows prompt replacement by reinstalling the callback handler.

Risks:
- `change_prompt` is declared `int` but has no return statement.
- Uses fixed-size `strcpy`/`sprintf` into small buffers.
- Terminal settings are restored only on EOF path in `process_line`; abnormal exit/signals are not handled.
- Uses undocumented `rl_refresh_line(0, 0)` per its own comment.

Study notes:
- The key lesson is that the callback API leaves more terminal-management responsibility with the caller.
- Prompt changing is implemented by reinstalling the handler, not by mutating a live `rl_prompt`.
