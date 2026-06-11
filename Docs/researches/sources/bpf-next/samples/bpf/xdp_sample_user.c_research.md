# Research: sources/bpf-next/samples/bpf/xdp_sample_user.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/xdp_sample_user.c`
- Purpose: reusable userspace framework for XDP samples that sizes/maps stats maps, installs XDP programs, periodically aggregates per-CPU counters, and prints terse or verbose summaries.
- Key pieces: maintains `sample_map[]`, `sample_mmap[]`, installed program descriptors, and `sample_out`; `sample_setup_maps()` sets map sizes before load, `__sample_init()` mmaps maps and prepares signalfd handling, `sample_install_xdp()` attaches programs while tracking IDs, and `sample_run()` uses `timerfd` + `poll()` to collect/print stats; a large set of `stats_get_*` helpers format each counter family.
- Integration/risk/study notes: central dependency for higher-level samples like `xdp_router_ipv4_user.c`; it assumes specific map ordering and semantics across `NUM_MAP`; because it mmaps BPF array maps directly, pre-load map sizing and struct layout stability are part of the ABI.
