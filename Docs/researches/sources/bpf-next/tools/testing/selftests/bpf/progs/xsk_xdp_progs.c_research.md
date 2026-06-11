# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/xsk_xdp_progs.c

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/xsk_xdp_progs.c`
- **Purpose:** Collection of XDP/AF_XDP redirect fixtures covering plain redirect, drop alternation, metadata population, shared-UMEM fanout, and tail adjustment on frags-enabled programs.
- **Key symbols/config:** `xsk` XSKMAP; mutable globals `idx`, `adjust_value`, `count`; program variants `xsk_def_prog`, `xsk_xdp_drop`, `xsk_xdp_populate_metadata`, `xsk_xdp_shared_umem`, `xsk_xdp_adjust_tail`.
- **Dependencies/integration/risk notes:** Includes `xsk_xdp_common.h` for `struct xdp_info`, `MAX_SOCKETS`, `PKT_HDR_ALIGN`. Tail-adjust path explicitly propagates `-EOPNOTSUPP` back to userspace through global `adjust_value`; shared-UMEM fanout indexes by last destination MAC byte and rejects out-of-range indices.
