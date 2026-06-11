# Research: sources/binutils-gdb/sim/m68hc11/interrupts.h

Source group: `group-000628-a6e1cfe9ea0d`
Grouped report: `Docs/researches/groups/group-000628-a6e1cfe9ea0d_research.md`

## `sources/binutils-gdb/sim/m68hc11/interrupts.h`
- Purpose: declares the 68HC11/68HC12 interrupt model used by the simulator: interrupt IDs, pending-state bookkeeping, history, and the public interrupt-management API.
- Important symbols/configuration: `enum M6811_INT` defines vector/order indexes; `struct interrupt_def` maps hardware flag/enable bits to interrupt numbers; `struct interrupt` tracks raise cycle/count/stop mode; `struct interrupts` owns pending mask, vector base, priority order, stats, and a fixed `MAX_INT_HISTORY` ring.
- Dependencies/integration: depends on simulator core types like `SIM_DESC`, `sim_cpu`, `uint16_t`, `int64_t`; consumed by CPU code through `interrupts_initialize/reset/update_pending/process/raise/info`.
- Risks/study notes: `pending_mask` is `unsigned long`, so the enum size must stay within host word width; callers must refresh pending state whenever IO registers change; vector base and priority are runtime-configured, so correctness depends on register-side code updating this state consistently.
