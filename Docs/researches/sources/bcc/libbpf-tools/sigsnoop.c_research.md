# Research: sources/bcc/libbpf-tools/sigsnoop.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/sigsnoop.c`
CLI/loader for `sigsnoop`: parses PID/signal/failure/name modes, toggles between syscall-only and tracepoint-only attachment, loads the skeleton, and prints perf-buffer events. Important symbols are `sig_name[]`, `parse_arg()`, `support_bpf_task_from_pid()`, and the autoload switches on `sig_trace` vs the `kill*`/`tkill*`/`tgkill*` probes. Biggest visible risk is that `-s` rejects signals above 31 even though the tool claims standard and real-time signal coverage; `support_bpf_task_from_pid()` also probes BTF without visible cleanup, which is harmless for this short-lived tool but worth noting.
