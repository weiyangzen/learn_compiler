# Research: sources/bpf-next/kernel/debug/debug_core.c

Source group: `group-003910-b2319dd44c5a`
Grouped report: `Docs/researches/groups/group-003910-b2319dd44c5a_research.md`

## `sources/bpf-next/kernel/debug/debug_core.c`
Purpose: central KGDB/KDB runtime: debugger entry/exit, CPU rendezvous, breakpoint management, I/O module registration, panic/reboot/sysrq hooks, and console forwarding.

Important symbols/configuration:
- Global state: `kgdb_info[]`, `kgdb_connected`, `kgdb_active`, `dbg_io_ops`, `dbg_kdb_mode`, `kgdb_break[]`.
- Entry paths: `kgdb_handle_exception()`, `kgdb_nmicallback()`, `kgdb_nmicallin()`, `kgdb_breakpoint()`.
- Breakpoint helpers: `dbg_set_sw_break()`, `dbg_activate_sw_breakpoints()`, `dbg_remove_all_break()`.
- Early params: `nokgdbroundup`, `kgdbcon`, `kgdbwait`.

Dependencies/integration:
- Integrates with architecture KGDB hooks, SMP/NMI roundups, KDB, the GDB remote stub, sysrq, reboot notifiers, tracing, watchdog touching, and security lockdown.
- Uses raw spinlocks plus `atomic_t` state to coordinate a single debugger master and parked slave CPUs.

Risks:
- Recursive exception handling is intentionally harsh; some cases panic after clearing all breakpoints.
- SMP rendezvous waits on CPU counts and can time out, leaving partial debugger participation.
- Correctness depends on arch hooks for breakpoint install/remove, single-step, and hardware break handling.

Study notes:
- `kgdb_cpu_enter()` is the main control loop and worth reading end-to-end.
- The master/slave split and `dbg_master_lock`/`dbg_slave_lock` explain how all CPUs are frozen during a session.
