# Research: sources/binutils-gdb/gdb/fork-child.c

Source group: `group-000307-e21aaf48127f`
Grouped report: `Docs/researches/groups/group-000307-e21aaf48127f_research.md`

## `sources/binutils-gdb/gdb/fork-child.c`
- Purpose: Unix inferior startup support around fork/vfork, tty/session setup, startup state tracking, and related CLI settings.
- Key symbols: `exec_wrapper`, `get_exec_wrapper`, `gdb_flush_out_err`, `prefork_hook`, `postfork_hook`, `postfork_child_hook`, `gdb_startup_inferior`, and CLI handlers for `exec-wrapper`/`startup-with-shell`.
- Dependencies: inferior/thread state, tty/session helpers (`new_tty_*`, `create_tty_session`, `gdb_setpgid`), nat `startup_inferior`, UI globals, and thread internal-state APIs.
- Integration role: coordinates debugger-side state around process creation so GDB can launch and attach to the freshly forked inferior reliably.
- Risks: `saved_ui` is a single global and assumes properly paired prefork/postfork flow; child-side code mutates process group/session and current UI early; stale startup state would be dangerous, hence `scoped_restore` around `inf->starting_up`.
- Study note: `gdb_startup_inferior` immediately marks all threads internally stopped after low-level startup, which matters for later scheduler/state assumptions.
