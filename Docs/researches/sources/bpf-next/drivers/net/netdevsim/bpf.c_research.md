# Research: sources/bpf-next/drivers/net/netdevsim/bpf.c

Source group: `group-002689-d345d0468d85`
Grouped report: `Docs/researches/groups/group-002689-d345d0468d85_research.md`

## `sources/bpf-next/drivers/net/netdevsim/bpf.c`
- Purpose: BPF offload simulation for netdevsim, covering verifier hooks, bound program lifecycle, TC/XDP offload state, and minimal offloaded map emulation.
- Important symbols: `struct nsim_bpf_bound_prog` tracks offloaded program state, debugfs directory, and load status; `nsim_bpf_verify_insn()` can inject verification delay and reject at final instruction; `nsim_bpf_offload()` manages the single active offloaded program slot on a netdevsim netdev; `nsim_bpf_setup_tc_block_cb()` enforces offload policy for TC cls_bpf; `nsim_xdp_set_prog()` handles XDP driver/offload acceptance gates; `struct nsim_bpf_bound_map` plus `nsim_bpf_map_ops` implement tiny ARRAY/HASH map storage with `NSIM_BPF_MAX_KEYS == 2`; `nsim_bpf_dev_init()` registers the simulated offload device and debugfs controls.
- Dependencies: BPF offload core (`bpf_offload_dev_create`, `bpf_prog_offload_ops`, `bpf_map_dev_ops`), TC offload APIs, XDP attachment helpers, debugfs, mutex/list infrastructure.
- Integration role: gives netdevsim a controllable fake hardware-offload backend for BPF selftests, verifier/offload behavior testing, and negative-path coverage.
- Risks: only one offloaded program slot exists per netdevsim netdev; offloaded map implementation is deliberately tiny and not representative of real hardware; some list operations, such as bound-map list insertion/removal, assume surrounding lifecycle is serialized elsewhere.
- Study notes: the key test knobs are debugfs booleans like `bpf_bind_accept`, `bpf_bind_verifier_accept`, `bpf_tc_accept`, `bpf_xdpoffload_accept`, and `bpf_map_accept`. This file is intentionally policy-heavy rather than datapath-heavy.
