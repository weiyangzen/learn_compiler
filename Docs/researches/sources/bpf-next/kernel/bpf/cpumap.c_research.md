# Research: sources/bpf-next/kernel/bpf/cpumap.c

Source group: `group-003901-5f14c9575b43`
Grouped report: `Docs/researches/groups/group-003901-5f14c9575b43_research.md`

## `sources/bpf-next/kernel/bpf/cpumap.c`
- Purpose: implementation of the `BPF_MAP_TYPE_CPUMAP` backend used by XDP redirect-to-CPU. It stores per-target-CPU queueing state, optional attached XDP cpumap program, and a per-destination kthread that converts frames to SKBs and runs GRO/network stack processing.
- Important symbols: `struct bpf_cpu_map_entry` holds the destination CPU, per-CPU bulk queues, shared `ptr_ring`, optional `prog`, `gro` state, and teardown work; `cpu_map_update_elem()` creates/replaces entries; `cpu_map_enqueue()` and `__cpu_map_flush()` implement the fast-path producer side; `cpu_map_kthread_run()` is the remote-consumer loop.
- Execution/integration role: supports both raw `xdp_frame` and tagged `skb` transport through the queue; optional `BPF_XDP_CPUMAP` program is loaded by `__cpu_map_load_bpf_program()` and run by `cpu_map_bpf_prog_run_*()` before SKB delivery or redirect/drop; `cpu_map_redirect()` plugs into generic XDP redirect map infrastructure.
- Configuration/dependencies: depends on XDP, ptr_ring, kthreads, workqueues, GRO, tracepoints, and BTF map registration. Map ops are exposed through `cpu_map_ops`, including lookup/update/delete/get-next-key/mem-usage/redirect.
- Risks/study notes: replacement/free is RCU-delayed and then workqueue-driven so producers flush safely before kthread teardown; `qsize` is sanity-limited to `16384`; per-CPU bulk queues rely on NAPI/softirq locality and `local_lock_nested_bh()` for PREEMPT_RT safety; queue elements may be either frames or bit-tagged SKBs, so pointer tagging must stay consistent across producer/consumer cleanup paths.
