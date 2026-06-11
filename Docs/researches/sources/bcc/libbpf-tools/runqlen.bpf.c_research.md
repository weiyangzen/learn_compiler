# Research: sources/bcc/libbpf-tools/runqlen.bpf.c

Source group: `group-000069-ea1c25ec6120`
Grouped report: `Docs/researches/groups/group-000069-ea1c25ec6120_research.md`

## `sources/bcc/libbpf-tools/runqlen.bpf.c`
Purpose: eBPF sampler for scheduler run-queue length, triggered by a perf event rather than tracepoints.

Important symbols/configuration:
- `targ_per_cpu` switches between one shared histogram and per-CPU histograms.
- `targ_host` chooses between host `rq->nr_running` and a helper-based cgroup-aware count from `cfs_rq`.
- `struct hist hists[MAX_CPU_NR] = {};` is global BSS data, mmap’d by userspace.
- `do_sample()` reads current task, derives queue length, subtracts one running task if present, bins the result, and increments either atomically or directly.

Dependencies:
- `core_fixes.bpf.h` provides `cfs_rq_get_nr_running_or_nr_queued()` compatibility logic.
- `runqlen.h` supplies histogram shape and `MAX_CPU_NR`.

Integration role:
- Attached to software perf events by `runqlen.c`; userspace periodically reads and zeroes the BSS histograms.

Risks:
- Hard upper bound `MAX_CPU_NR=128`; larger systems are rejected in userspace.
- Non-`per_cpu` mode relies on `__sync_fetch_and_add` for shared updates; `per_cpu` mode assumes each CPU writes only its own histogram slot.
- Queue length is capped into the last bucket, hiding very large run queues.

Study notes:
- The `slot--` adjustment makes the histogram represent queued work excluding the currently running task, so `0` means idle and `1` means exactly one running task.
