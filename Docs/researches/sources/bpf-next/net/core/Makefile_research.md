# Research: sources/bpf-next/net/core/Makefile

Source group: `group-004046-aa37d48c1d9d`
Grouped report: `Docs/researches/groups/group-004046-aa37d48c1d9d_research.md`

## `sources/bpf-next/net/core/Makefile`
- Purpose: build manifest for the networking core objects under `net/core`, with heavy feature gating through Kconfig symbols.
- Important symbols/configuration:
  - Base objects always built via `obj-y`, including core socket/buffer/device paths like `sock.o`, `skbuff.o`, `datagram.o`, `dev.o`, `xdp.o`, `gso.o`.
  - `bpf_sk_storage.o` is only built when `CONFIG_BPF_SYSCALL` is enabled; `sock_map.o` shares the same gate.
  - Many optional subsystems are independently gated: `CONFIG_PAGE_POOL`, `CONFIG_NETPOLL`, `CONFIG_TRACEPOINTS`, `CONFIG_LWTUNNEL_BPF`, `CONFIG_NET_DEVMEM`, `CONFIG_DEBUG_NET`, etc.
- Dependencies/integration role:
  - This file is the integration point that decides whether the source in this work item is linked into the networking core at all.
  - `datagram.o` is unconditional, so generic datagram helpers are always present in this subtree.
  - `bpf_sk_storage.o` depends on BPF syscall support being compiled in.
- Risks:
  - Behavior can differ sharply across configs; missing object inclusion may explain “symbol not found” or feature-absence issues.
  - Nearby feature gates imply cross-file coupling with optional infrastructure such as page pool, tracing, devmem, and BPF.
- Study notes:
  - Start here when mapping whether a runtime path is even build-reachable.
  - For subset A, the key relation is `datagram.o` unconditional vs `bpf_sk_storage.o` conditional on `CONFIG_BPF_SYSCALL`.
