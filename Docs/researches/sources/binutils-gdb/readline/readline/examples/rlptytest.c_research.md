# Research: sources/binutils-gdb/readline/readline/examples/rlptytest.c

Source group: `group-000589-44c008713e59`
Grouped report: `Docs/researches/groups/group-000589-44c008713e59_research.md`

## `sources/binutils-gdb/readline/readline/examples/rlptytest.c`
- Test harness for the Readline callback interface using an internal PTY, keeping Readline off the process’s real stdin/stdout.
- Important symbols: PTY globals `masterfd`/`slavefd`, signal handlers `sigint`/`sigwinch`, terminal helpers `tty_cbreak`, `tty_off_xon_xoff`, `tty_reset`, callback `rlctx_send_user_command`, and the `main_loop` `select` multiplexer.
- Dependencies: `openpty` (`<pty.h>` under the hardcoded `#if 1 /* LINUX */` path), Readline callback API, curses, termios/ioctl types, and history file `.history`.
- Integration role: standalone example for embedding Readline behind a PTY and driving it with `rl_callback_read_char`; it complements `rlfe.c` with a simpler callback-focused setup.
- Risks: `user_input()` allocates a buffer and never frees it on success, causing an unbounded leak; some required types/functions rely on transitive headers rather than explicit includes; signal handlers call non-async-safe cleanup; the `#if 1 /* LINUX */` include choice is non-portable.
- Study notes: the interesting part is the three-way data flow: real stdin -> PTY master, PTY slave -> Readline, Readline output -> PTY master -> stderr.
