# Research: sources/bpf-next/samples/bpf/trace_event_kern.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/trace_event_kern.c`
- Purpose: perf-event BPF sample that captures kernel/user stack IDs keyed by command name, records sample counts, and emits helper-debug information about perf timing and sampled addresses.
- Key pieces: `counts` hash map aggregates by `struct key_t { comm, kernstack, userstack }`; `stackmap` is a stack-trace map sized to `PERF_MAX_STACK_DEPTH`; `bpf_prog1()` ignores warmup samples, gets stack IDs, optionally reads `struct bpf_perf_event_value`, prints timing/address info, and increments `counts`.
- Integration/risk/study notes: driven by the paired userspace perf-event harness; helper `bpf_perf_prog_read_value()` is expected to fail for inherited task events, which the user-side test comments on; stack ID failures and map collision behavior are part of what the sample surfaces.
