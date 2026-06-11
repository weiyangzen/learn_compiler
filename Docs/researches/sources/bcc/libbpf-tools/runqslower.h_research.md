# Research: sources/bcc/libbpf-tools/runqslower.h

Source group: `group-000069-ea1c25ec6120`
Grouped report: `Docs/researches/groups/group-000069-ea1c25ec6120_research.md`

## `sources/bcc/libbpf-tools/runqslower.h`
Purpose: shared event ABI for `runqslower`.

Important symbols/configuration:
- `TASK_COMM_LEN` fixed at 16.
- `struct event` contains current task name, previous task name, latency in microseconds, current PID, and previous PID.

Dependencies:
- Must stay layout-compatible between BPF producer and userspace consumer.

Integration role:
- Defines the perf-buffer payload copied in `handle_event()` and filled in `runqslower.bpf.c`.

Risks:
- Uses fixed-size `comm` buffers, so names are truncated to kernel task-comm length.
- `pid_t` layout must match on both sides of the build.

Study notes:
- This header is pure ABI surface; any field reorder would break perf-event decoding.
