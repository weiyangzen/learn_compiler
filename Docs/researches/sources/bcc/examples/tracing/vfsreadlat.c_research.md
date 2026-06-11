# Research: sources/bcc/examples/tracing/vfsreadlat.c

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/tracing/vfsreadlat.c`
Purpose: kernel-side latency histogram for `vfs_read`, designed for pairing with `vfsreadlat.py`. It measures entry-to-return duration per PID and stores log2 microsecond buckets.

Important symbols/configuration: `start` is a `BPF_HASH` keyed by current PID/TID value from `bpf_get_current_pid_tgid()`, and `dist` is a plain `BPF_HISTOGRAM`. `do_entry()` stores `bpf_ktime_get_ns()`, while `do_return()` computes `delta / 1000` before bucketizing.

Dependencies/integration/risk/study notes: the program assumes one in-flight `vfs_read` per key; because the key is the full 32-bit low part, concurrent nested reads in the same thread would collide. It is a classic entry/return latency pattern.
