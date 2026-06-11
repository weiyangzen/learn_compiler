# Research: sources/binutils-gdb/gdb/unittests/scoped_ignore_signal-selftests.c

Source group: `group-000398-7405ee05b8b4`
Grouped report: `Docs/researches/groups/group-000398-7405ee05b8b4_research.md`

## `sources/binutils-gdb/gdb/unittests/scoped_ignore_signal-selftests.c`
- Purpose: tests `scoped_ignore_sigpipe` by writing to a broken pipe and observing `SIGPIPE` delivery suppression/restoration.
- Important symbols: `got_sigpipe`, `handle_sigpipe`, `check_pipe_write`, `scoped_ignore_sigpipe`.
- Dependencies: `gdbsupport/scoped_ignore_signal.h`, `gdbsupport/scope-exit.h`, POSIX `signal`, `pipe`, `write`, optionally `sigprocmask`, gated by `SIGPIPE`.
- Integration role: validates nested RAII suppression of `SIGPIPE`, important around socket/pipe writes where EPIPE should be handled without process-level signal effects.
- Risks/study notes: test is Unix-specific and relies on exact signal/EPIPE behavior; nesting correctness is explicitly covered.
