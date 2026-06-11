# Research: sources/bpf-next/samples/bpf/xdp_sample.bpf.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/xdp_sample.bpf.c`
- Purpose: library-style BPF instrumentation module that attaches to XDP-related tracepoints and records per-CPU/per-device statistics into mmappable maps.
- Key pieces: declares common maps like `rx_cnt`, `redir_err_cnt`, `cpumap_enqueue_cnt`, `cpumap_kthread_cnt`, `exception_cnt`, `devmap_xmit_cnt`, and `devmap_xmit_cnt_multi`; `from_match[]`, `to_match[]`, `nr_cpus`, and `cpumap_map_id` are `const volatile` filters configurable from userspace; tp_btf programs aggregate redirect errors, cpumap activity, exceptions, and devmap xmits with `NO_TEAR_*` updates.
- Integration/risk/study notes: shared by router and likely other XDP samples through the companion headers and userspace framework; it is tracepoint-only and not a packet-processing program itself; stats layout is optimized for mmap-based readers, so map sizing and CPU counts must be coordinated before load.
