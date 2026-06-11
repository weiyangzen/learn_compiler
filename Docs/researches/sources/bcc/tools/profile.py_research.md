# Research: sources/bcc/tools/profile.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/profile.py`
Purpose: modern CPU profiler using `BPF_PROG_TYPE_PERF_EVENT`, optional PID namespace translation, container filters, configurable hash/stack storage, and hardware `cpu-cycles` preferred over software `cpu-clock`. Important symbols/config: validators `positive_int_list`/`stack_id_err`, maps `counts` and `stack_traces`, perf handler `do_perf_event`, CLI options `--hash-storage-size`, `--stack-storage-size`, `-C`, `-A`, and idle exclusion via `pid == 0`. Dependencies/integration: uses `filter_by_containers`, `PerfType/PerfHWConfig/PerfSWConfig`, runtime probing of `bpf_get_ns_current_pid_tgid` support, and stderr redirection to suppress perf attach fallback noise. Risks/study notes: kernel IP collection is architecture-aware but still conditional on page-offset heuristics; hash-table-full and stack-collision warnings are surfaced explicitly; thread filters accept comma-separated lists, unlike the old profiler.
