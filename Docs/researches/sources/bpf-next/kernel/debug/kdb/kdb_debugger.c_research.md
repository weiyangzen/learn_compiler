# Research: sources/bpf-next/kernel/debug/kdb/kdb_debugger.c

Source group: `group-003911-ee23bebce6b8`
Grouped report: `Docs/researches/groups/group-003911-ee23bebce6b8_research.md`

## `sources/bpf-next/kernel/debug/kdb/kdb_debugger.c`
- Purpose: bridge KDB’s command loop to KGDB’s trap/exception machinery. It exports `kdb_poll_funcs` and `kdb_poll_idx` so console input backends can be shared with the debugger core.
- Important symbols: `kdb_common_init_state()`/`kdb_common_deinit_state()` sync `kdb_initial_cpu`, `kdb_current_task`, and `kdb_current_regs` from `kgdb_info`; `kdb_stub()` is the main entrypoint that classifies the stop reason, strips/reinstalls breakpoints, runs `kdb_main_loop()`, and returns KGDB resume codes via `gdbstub_state()`.
- Dependencies/integration: tightly coupled to `kgdb_state`, `kgdb_info`, `kdb_breakpoints`, `dbg_io_get_char`, and KDB global state flags from `kdb_private.h`; also consults NMI state, `instruction_pointer()`, and arch PC helpers.
- Risks/study notes: heavily stateful and flag-driven (`REENTRY`, `SSBPT`, `DOING_SS`, `CATASTROPHIC`); behavior changes on oops/NMI/CPU-switch paths, so this file is the best place to trace debugger session lifecycle and KDB<->KGDB handoff.
