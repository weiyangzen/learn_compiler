# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_perf_skip.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_perf_skip.c`
Perf-event filtering test that returns nonzero unless the sampled instruction pointer matches global `ip`. Important symbol is `PT_REGS_IP(&data->regs)`. Integration-wise it validates event skipping semantics through program return values.
