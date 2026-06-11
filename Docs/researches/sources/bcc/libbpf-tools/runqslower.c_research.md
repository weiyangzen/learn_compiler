# Research: sources/bcc/libbpf-tools/runqslower.c

Source group: `group-000069-ea1c25ec6120`
Grouped report: `Docs/researches/groups/group-000069-ea1c25ec6120_research.md`

## `sources/bcc/libbpf-tools/runqslower.c`
Purpose: CLI/front-end for `runqslower`; configures filters, attaches the BPF program, and prints perf-buffer events live.

Important symbols/configuration:
- `struct env` supports TGID filter (`-p`), TID filter (`-t`), comm-prefix filter (`-c`), minimum latency, previous-task display, and verbosity.
- `parse_arg()` validates positive PID/TID/min_us and warns when `comm` exceeds `TASK_COMM_LEN - 1`.
- `handle_event()` copies perf-buffer payload into a local `struct event` before printing, avoiding alignment assumptions.
- `handle_lost_events()` reports perf-buffer loss.
- `perf_buffer__new(..., 64, ...)` creates the streaming channel.

Dependencies:
- `runqslower.skel.h` generated skeleton.
- `trace_helpers.h` for timestamps and `probe_tp_btf()`.
- libbpf perf-buffer APIs.

Integration role:
- Feeds userspace filter values into BPF `rodata`.
- Negotiates between BTF tracepoints and raw tracepoints.
- Renders per-event latency records rather than interval summaries.

Risks:
- `env.comm = strdup(arg)` is never freed; benign for a short-lived CLI but still a leak.
- Lossy perf-buffer delivery is possible under load; only reported after the fact.
- Filtering by `-p` sets `targ_tgid`, while `-t` sets `targ_pid`; combined semantics depend entirely on the BPF-side checks.

Study notes:
- Output format is intentionally flat and grep-friendly.
- The timestamp is produced in userspace at receive time, not taken from the kernel event.
