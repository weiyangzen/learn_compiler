# Research: sources/binutils-gdb/gdbserver/fork-child.cc

Source group: `group-000405-8f9940ee7eb6`
Grouped report: `Docs/researches/groups/group-000405-8f9940ee7eb6_research.md`

## `sources/binutils-gdb/gdbserver/fork-child.cc`
- Supplies Unix fork lifecycle hooks used when gdbserver spawns an inferior.
- Key hooks: `prefork_hook` resets signal handlers and clears `client_state.cont_thread`; `postfork_child_hook` calls `gdb_setpgid`; `post_fork_inferior` hands terminal foreground ownership to child, marks `process_info::starting_up`, runs `startup_inferior`, updates current-thread status, and announces the created process.
- Depends on job-control helpers, fork-inferior interfaces, client/process/thread globals, terminal APIs (`tcgetpgrp`, `tcsetpgrp`), and `signal`.
- Integration role: bridges generic inferior-launch machinery with gdbserver runtime state so register/memory access is deferred until architecture detection/startup completes.
- Risks/study notes: terminal handoff is conditional on `SIGTTOU`; `starting_up` is intentionally not scoped-restored because failure paths may delete the process object before unwinding.
