# Research: sources/bcc/libbpf-tools/offcputime.bpf.c

Source group: `group-000067-e53338f5d387`
Grouped report: `Docs/researches/groups/group-000067-e53338f5d387_research.md`

## `sources/bcc/libbpf-tools/offcputime.bpf.c`
- **Purpose:** eBPF engine for attributing off-CPU time to kernel/user stack traces on `sched_switch`.
- **Important symbols/configuration:** Ro-data filters include kernel-only/user-only flags, block-time range, PID/TGID filters, and task-state filter. `start` stores `internal_key { start_ts, key_t }` by PID, `stackmap` stores stacks, `info` aggregates `val_t.delta` by `key_t`, and `tgids`/`pids` maps encode allow-lists. `handle_sched_switch()` records stacks on `prev` switch-out and charges elapsed time to `next` when it runs again.
- **Dependencies/integration/risks:** Depends on `offcputime.h` and `core_fixes.bpf.h`. It supports `tp_btf/sched_switch` and `raw_tp/sched_switch`. Risks/study notes: map keying by PID with special handling for idle task IDs is subtle; stack capture failures are preserved as negative IDs for user-space reporting; and `allow_record()` is applied only to `prev`, so accounting semantics follow “record a block when a monitored task is switched out, finish it when that same task returns.”
