# Research: sources/bpf-next/tools/bpf/bpftool/perf.c

Source group: `group-004416-f0bda6c0f992`
Grouped report: `Docs/researches/groups/group-004416-f0bda6c0f992_research.md`

## `sources/bpf-next/tools/bpf/bpftool/perf.c`
- Purpose: implements `bpftool perf show|list`, scanning `/proc/*/fd` and using `bpf_task_fd_query()` to find perf-event-based BPF attachments.
- Important symbols: `has_perf_query_support()`, `show_proc()`, `print_perf_json()`, `print_perf_plain()`, `do_show()`.
- Dependencies: kernel task FD query API via libbpf, `/proc` filesystem scanning, and JSON helpers from `main.h`.
- Integration role: diagnostic surface for tracepoints/kprobes/uprobes/raw_tracepoints reached through perf-event file descriptors rather than `bpf_link`.
- Risks: support detection keys off errno `524` (`ENOTSUPP`) numerically; full `/proc` scan is potentially expensive and permission-sensitive; only prints attachment types supported by `bpf_task_fd_query()`.
- Study notes: unlike `link.c`, this command is process-centric rather than object-centric.
