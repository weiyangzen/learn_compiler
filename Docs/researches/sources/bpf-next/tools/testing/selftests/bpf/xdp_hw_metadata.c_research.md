# Research: sources/bpf-next/tools/testing/selftests/bpf/xdp_hw_metadata.c

Source group: `group-004606-337fe5ce5f47`
Grouped report: `Docs/researches/groups/group-004606-337fe5ce5f47_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/xdp_hw_metadata.c`
Purpose: a functional real-hardware testbed for XDP RX/TX metadata, AF_XDP redirect, HW timestamps, checksum offload, VLAN metadata, and optional launch-time scheduling. Important symbols include the custom `struct xsk`, `xdp_hw_metadata` skeleton, `xdp_metadata.h` parsing helpers, XSK UMEM/rings, qdisc/ethtool shell configuration via `run_command`, and verification routines for XDP metadata and skb timestamping. Integration role: ties together an XDP program, AF_XDP sockets, NIC offloads, and Linux traffic control to validate metadata delivery end to end. Risks/study notes: highly environment-dependent and side-effectful; it mutates qdisc/ethtool state, expects hardware capabilities, and mixes user-space packet crafting with timing-sensitive assertions.
