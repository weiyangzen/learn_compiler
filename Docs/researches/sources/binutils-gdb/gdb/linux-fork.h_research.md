# Research: sources/binutils-gdb/gdb/linux-fork.h

Source group: `group-000323-40f0ad0e6081`
Grouped report: `Docs/researches/groups/group-000323-40f0ad0e6081_research.md`

## `sources/binutils-gdb/gdb/linux-fork.h`
- Purpose: exports the small public surface of Linux checkpoint/fork support to the rest of GDB.
- Important symbols: `add_fork`, `find_fork_pid`, `linux_fork_killall`, `linux_fork_mourn_inferior`, `linux_fork_detach`, `forks_exist_p`, `linux_fork_checkpointing_p`.
- Dependencies/integration: forward-declares `fork_info`, `lwp_info`, and `inferior`; callers use this header to interact with checkpoint bookkeeping without seeing implementation details like registry storage or CLI commands.
- Risks/study notes: interface is intentionally narrow; most invariants live only in `linux-fork.c`, so call sites must rely on that module for lifecycle correctness.
