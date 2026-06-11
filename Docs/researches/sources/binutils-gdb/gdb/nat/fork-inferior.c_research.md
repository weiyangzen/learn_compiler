# Research: sources/binutils-gdb/gdb/nat/fork-inferior.c

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/fork-inferior.c`
- Purpose: shared Unix inferior-launch path for GDB/GDBserver, covering argument vector construction, optional shell wrapping, fork/vfork, exec, and startup trap draining.
- Important symbols/configuration: `execv_argv` helper class; `escape_bang_in_quoted_argument`; `fork_inferior`; `startup_inferior`; fatal child-side helpers `trace_start_error*`; `START_INFERIOR_TRAPS_EXPECTED` logic is consumed from the header.
- Dependencies/integration: hooks into target/process abstractions (`prefork_hook`, `postfork_hook`, `target_wait`, `target_continue`, terminal handling, `get_exec_wrapper`, `startup_with_shell`, `get_inferior_cwd`); uses `gdb::argv_vec`/`gdb_argv` for argv ownership and tokenization.
- Risks/study notes: the vfork path is constrained to async-signal-safe child work before `exec`; the code carefully expands cwd before forking and restores `environ` after a vforked child. Shell quoting is subtle, especially for quotes and `!` in csh-like shells.
