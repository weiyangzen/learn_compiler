# Research: sources/bpf-next/include/net/xdp_sock.h

Source group: `group-003841-c7f766a5d2b3`
Grouped report: `Docs/researches/groups/group-003841-c7f766a5d2b3_research.md`

## `sources/bpf-next/include/net/xdp_sock.h`

- Purpose: AF_XDP internal socket/UMEM/map definitions plus TX metadata helper hooks.
- Important symbols/configuration: `struct xdp_umem`, `xsk_map`, `xdp_sock`; socket state enum (`XSK_READY`, `XSK_BOUND`, `XSK_UNBOUND`); `XDP_UMEM_SG_FLAG`; driver-facing `struct xsk_tx_metadata_ops`; config-gated helpers for generic receive, map redirect/flush, and TX metadata submission/completion.
- Dependencies: BPF maps, workqueues, mm/page ownership, xsk queues/pools, sk_buff, optional `CONFIG_XDP_SOCKETS`.
- Integration role: internal bridge between AF_XDP socket state, BPF XSK maps, UMEM lifetime, and device TX metadata offload support.
- Risks/study notes: `struct sock` must remain first in `xdp_sock`; metadata helpers are intentionally permissive and silently no-op on absent metadata, so drivers cannot assume requests are always present; feature-disabled stubs return `-ENOTSUPP`/`-EOPNOTSUPP` or do nothing.
