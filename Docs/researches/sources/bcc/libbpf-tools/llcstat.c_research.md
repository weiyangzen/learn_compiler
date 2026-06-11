# Research: sources/bcc/libbpf-tools/llcstat.c

Source group: `group-000066-476ef6862744`
Grouped report: `Docs/researches/groups/group-000066-476ef6862744_research.md`

## `sources/bcc/libbpf-tools/llcstat.c`
User-space perf-event setup and reporting tool for LLC stats. It parses sample period, duration, verbosity, and optional per-thread mode; opens two hardware perf events per CPU (`PERF_COUNT_HW_CACHE_MISSES` and `PERF_COUNT_HW_CACHE_REFERENCES`), attaches the two BPF perf-event programs, sleeps for the requested duration, then dumps and clears the `infos` map. `print_map()` computes hit rate as `(ref - miss) / ref` with saturation at zero and prints totals across all keys. Dependencies include libbpf CPU enumeration, raw `perf_event_open`, CO-RE BTF setup, and the generated skeleton. Risks/study notes: `sleep(env.duration)` ignores early `SIGINT` except for setting `exiting`, so the signal handler does not currently break the sleep-based wait loop; offline CPUs are skipped gracefully; output key order follows map iteration, not sorting.
