# Research: sources/binutils-gdb/sim/ppc/cpu.c

Source group: `group-000636-041f828a2a80`
Grouped report: `Docs/researches/groups/group-000636-041f828a2a80_research.md`

## `sources/binutils-gdb/sim/ppc/cpu.c`
Implements the opaque `_cpu` object: architectural registers, PC, physical/virtual memory handles, monitor/OS/model hooks, event timing, interrupts, reservation state, and optional idecode cache. Important routines are `cpu_create`, `cpu_init`, PC control (`cpu_set/get_program_counter`, `cpu_restart`, `cpu_halt`), time base/decrementer scheduling, cache flush helpers, VM/TLB accessors, and `cpu_synchronize_context` which flushes decode cache then re-syncs VM from SPR/SR/MSR. Integration runs through `vm_*`, `psim_*`, `event_queue_*`, `model_*`, and interrupt helpers. Risks/study notes: `cpu_error` uses `vsprintf` into a fixed 1 KB buffer then checks length afterward, so overflow detection is too late; decrementer semantics intentionally trigger on positive-to-negative transition; VM init is delayed until device-tree setup.
