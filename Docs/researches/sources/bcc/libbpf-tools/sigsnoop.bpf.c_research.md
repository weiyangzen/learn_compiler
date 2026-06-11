# Research: sources/bcc/libbpf-tools/sigsnoop.bpf.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/sigsnoop.bpf.c`
eBPF side of signal tracing: it records `kill`/`tkill`/`tgkill` entry state in `values`, emits completed events through `events`, and can alternatively emit directly from `signal_generate`. Key configuration is via rodata (`filtered_pid`, `target_signals`, `failed_only`); `get_tcomm()` uses `bpf_task_from_pid` when available and otherwise writes `"N/A"`. Main risks are the signal bitmask design (`1 << (sig - 1)` in an `int`) and direct filtering logic: user space only populates 1..31, so the advertised real-time signal support is not actually wired through here.
