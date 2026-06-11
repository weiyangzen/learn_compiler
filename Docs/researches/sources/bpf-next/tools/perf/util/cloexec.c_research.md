# Research: sources/bpf-next/tools/perf/util/cloexec.c

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/cloexec.c`
- Purpose: runtime probe for whether `perf_event_open` supports `PERF_FLAG_FD_CLOEXEC`.
- Important symbols/config: static cached `flag`, `perf_flag_probe`, exported `perf_event_open_cloexec_flag`.
- Dependencies: `sys_perf_event_open`, `sched_getcpu`, perf event attr ABI, error formatting, and `WARN_ONCE`.
- Integration role: centralizes feature detection so perf can pass the cloexec flag only on kernels that accept it.
- Risks: probe depends on error-code interpretation (`EINVAL`, `EBUSY`, `EACCES`); static cache is unsynchronized but effectively benign; fallback path changes pid from `-1` to `0` to avoid access denials affecting detection.
- Study notes: the probe compares behavior with and without the flag to distinguish “flag unsupported” from broader perf_event_open failures.
