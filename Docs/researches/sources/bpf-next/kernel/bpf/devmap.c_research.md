# Research: sources/bpf-next/kernel/bpf/devmap.c

Source group: `group-003902-7b6d28da16f9`
Grouped report: `Docs/researches/groups/group-003902-7b6d28da16f9_research.md`

## `sources/bpf-next/kernel/bpf/devmap.c`
- Purpose: implements `BPF_MAP_TYPE_DEVMAP` and `BPF_MAP_TYPE_DEVMAP_HASH`, the backend for XDP redirect and broadcast/exclude-ingress fanout.
- Important symbols: `struct xdp_dev_bulk_queue`, `struct bpf_dtab_netdev`, `struct bpf_dtab`, `dev_map_alloc/free`, `dev_map_update_elem`, `dev_map_redirect`, `dev_map_enqueue_multi`, `dev_map_notification`.
- Configuration/details: value sizes are restricted to `ifindex` alone or `ifindex + prog fd`; hash devmaps require `max_entries` safe for `roundup_pow_of_two()`. Maps are forced `BPF_F_RDONLY_PROG` because lookup returns direct pointers to stored values.
- Dependencies: XDP frame/buff helpers, netdevice notifiers, RCU, per-CPU bulk queues, optional attached XDP programs (`BPF_XDP_DEVMAP`), `__bpf_xdp_redirect_map()`.
- Integration role: control plane uses `xchg()/cmpxchg()` plus RCU so datapath lookups remain lockless. Datapath batches per-device TX via `xdp_bulkq`, and map ops publish redirect callbacks through `dev_map_ops` / `dev_map_hash_ops`.
- Risks: correctness depends on flush discipline from drivers (`xdp_do_flush()`/NAPI comments are central). Netdevice unregister races are handled carefully but are subtle. Broadcast/multi-redirect paths clone frames/skbs for all-but-last target and can fail with allocation errors.
- Study notes: separate the code mentally into three layers: map storage/update, XDP enqueue/flush datapath, and netdevice lifecycle cleanup.
