# Research: sources/bcc/libbpf-tools/runqslower.bpf.c

Source group: `group-000069-ea1c25ec6120`
Grouped report: `Docs/researches/groups/group-000069-ea1c25ec6120_research.md`

## `sources/bcc/libbpf-tools/runqslower.bpf.c`
Purpose: eBPF tracer for individual high-latency run-queue events; emits one perf-buffer event per task whose queue delay exceeds a threshold.

Important symbols/configuration:
- `targ_comm`, `filter_comm`, `min_us`, `targ_pid`, `targ_tgid` are `rodata` filters.
- `start` stores enqueue timestamps by PID.
- `events` is a `BPF_MAP_TYPE_PERF_EVENT_ARRAY` used for streaming `struct event`.
- `comm_allowed()` implements prefix matching against `targ_comm`.
- `trace_enqueue()` filters by TGID, PID, and command prefix before recording enqueue time.
- `handle_switch()` re-enqueues `prev` if it stayed runnable, calculates `delta_us` for `next`, fills `struct event`, and emits it.

Dependencies:
- `runqslower.h` for emitted event layout.
- `core_fixes.bpf.h` for `get_task_state()`.
- CO-RE task field access via `BPF_CORE_READ` and `BPF_CORE_READ_STR_INTO`.

Integration role:
- Loaded by `runqslower.c`; supports both BTF and raw tracepoints just like `runqlat`.

Risks:
- If `min_us && delta_us <= min_us`, the function returns before deleting the `start` entry; that can leave stale timestamps and grow map occupancy until a later switch/delete for the same PID.
- `start` is capped at 10240 entries; overload can lose events.
- Command filtering is prefix-based and truncates to `TASK_COMM_LEN`, so similarly prefixed commands are indistinguishable.
- `preempt` is unused; semantics depend only on runnable state and switch timing.

Study notes:
- This is the “slow-path event stream” counterpart to `runqlat`’s aggregated histogram model.
- The event includes both current and previous task identity so userspace can optionally print scheduler handoff context.
