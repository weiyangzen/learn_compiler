# Research: sources/bcc/libbpf-tools/futexctn.bpf.c

Source group: `group-000066-476ef6862744`
Grouped report: `Docs/researches/groups/group-000066-476ef6862744_research.md`

## `sources/bcc/libbpf-tools/futexctn.bpf.c`
Kernel-side tracepoint program that measures futex wait contention latency specifically for `FUTEX_WAIT`. It uses `start` to remember per-thread entry timestamp and futex user address, `stackmap` for user stack capture, and `hists` keyed by `struct hist_key` to accumulate log2 histograms plus min/max/count totals. `futex_enter()` filters by PID, TID, and lock address before storing state; `futex_exit()` computes elapsed time, optionally folds keys to per-process summary mode, converts to usec or msec, updates histogram buckets atomically, and records `comm`. Dependencies are Linux syscall tracepoint layouts, `bits.bpf.h` for `log2l`, and the shared histogram structs in `futexctn.h`. Risks/study notes: only successful futex exits (`ret >= 0`) are counted; failed waits are dropped; stack capture is skipped in summary mode; min/max use lock-free CAS patterns that are correct enough for aggregate stats but can race under heavy contention.
