# Research: sources/bpf-next/samples/bpf/tracex6_user.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/tracex6_user.c`
- Purpose: multi-process test harness for the perf-event-read sample across all CPUs and several perf event types.
- Key pieces: `check_on_cpu()` pins the child to one CPU, installs that CPU’s perf FD into `counters`, triggers the first kprobe via `bpf_map_get_next_key()`, then validates `values` and `values2`; `test_bpf_perf_event()` repeats this for cycles, clock, raw retired instructions, cache loads/misses, and an MSR event.
- Integration/risk/study notes: depends on perf syscall access and internal kprobe targets from the kernel sample; it forks once per configured CPU and uses `assert()` heavily, so failures abort abruptly; comments note some event types may fail under qemu.
