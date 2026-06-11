# Research: sources/bpf-next/samples/bpf/trace_output_user.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/trace_output_user.c`
- Purpose: benchmark-like userspace consumer for the perf-event-output sample, counting events until `MAX_CNT` and reporting receive rate.
- Key pieces: attaches `bpf_prog1`, opens a `perf_buffer`, validates the emitted cookie in `print_bpf_output()`, and starts a `dd if=/dev/zero of=/dev/null` producer pinned with `taskset 1`.
- Integration/risk/study notes: depends on `argv[0].bpf.o`; `kill(0, SIGINT)` sends `SIGINT` to the entire process group, so this sample is disruptive outside a contained test shell; `popen()` result is intentionally ignored and never `pclose()`d because the test ends by group signal.
