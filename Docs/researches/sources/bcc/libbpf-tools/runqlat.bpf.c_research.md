# Research: sources/bcc/libbpf-tools/runqlat.bpf.c

Source group: `group-000069-ea1c25ec6120`
Grouped report: `Docs/researches/groups/group-000069-ea1c25ec6120_research.md`

## `sources/bcc/libbpf-tools/runqlat.bpf.c`
Purpose: eBPF side of `runqlat`, measuring scheduler run-queue latency from wakeup/enqueue to actual execution and accumulating it into log2 histograms.

Important symbols/configuration:
- `filter_cg`, `targ_per_process`, `targ_per_thread`, `targ_per_pidns`, `targ_ms`, `targ_tgid` are userspace-populated `rodata` controls.
- `cgroup_map` holds one target cgroup for optional filtering.
- `start` maps `pid -> enqueue timestamp(ns)`.
- `hists` maps a histogram key to `struct hist`; key is `tgid`, `pid`, pid namespace inode, or `-1`/`0xffffffff` for global aggregation.
- `trace_enqueue()` records enqueue time.
- `handle_switch()` computes latency, chooses histogram key, converts to us/ms, bins via `log2l()`, and deletes the `start` entry.
- `pid_namespace()` derives pid namespace inode from `task->thread_pid->numbers[level].ns->inum`.

Dependencies:
- CO-RE/vmlinux access through `BPF_CORE_READ`, `bpf_core_read`.
- Helper headers: `bits.bpf.h` for `log2l`, `maps.bpf.h`, `core_fixes.bpf.h` for `get_task_state()` compatibility, and shared ABI in `runqlat.h`.

Integration role:
- Loaded by `runqlat.c` via the generated skeleton.
- Supports both `tp_btf/*` and `raw_tp/*` variants; userspace disables one set depending on kernel support.

Risks:
- `start` is bounded (`MAX_ENTRIES=10240`); heavy churn can drop timestamps.
- Repeated wakeups for the same PID overwrite the prior timestamp.
- Cgroup filtering uses `bpf_current_task_under_cgroup()` at trace time; filtering is tied to the current task context, not an explicit target-task cgroup lookup.
- Aggregate mode uses unsigned key `0xffffffff`; userspace must handle that sentinel consistently.

Study notes:
- This is a standard enqueue/switch delta pattern.
- The `prev` task is re-enqueued on involuntary context switch only when `get_task_state(prev) == TASK_RUNNING`, matching runnable-task latency semantics.
