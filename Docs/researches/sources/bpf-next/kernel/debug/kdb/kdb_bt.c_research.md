# Research: sources/bpf-next/kernel/debug/kdb/kdb_bt.c

Source group: `group-003910-b2319dd44c5a`
Grouped report: `Docs/researches/groups/group-003910-b2319dd44c5a_research.md`

## `sources/bpf-next/kernel/debug/kdb/kdb_bt.c`
Purpose: KDB stack-trace commands for current task, arbitrary task, all tasks, and per-CPU current tasks.

Important symbols/configuration:
- `kdb_show_stack()` selects either local `show_stack()` or remote-CPU backtrace via `kdb_dump_stack_on_cpu()`.
- Main command handler `kdb_bt()` implements `bt`, `btp`, `btt`, `bta`, and `btc`.
- `kdb_bt1()` performs per-task filtering and optional prompting.

Dependencies/integration:
- Uses task iteration, CPU/task mapping helpers, KDB process-state filtering, and watchdog touching during long traversals.
- Remote CPU backtraces rely on KGDB slave CPUs already being trapped in the debugger.

Risks:
- Remote stack dumping only works when the target CPU is stopped in debugger context.
- `bta` can iterate widely; prompt behavior and command interrupt handling matter for usability.

Study notes:
- `btc` is the most KGDB-specific path; `btp/btt` are simpler task-selection wrappers around the same traceback helper.
