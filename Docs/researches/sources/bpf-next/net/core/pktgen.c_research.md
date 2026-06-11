# Research: sources/bpf-next/net/core/pktgen.c

Source group: `group-004050-cf5c8ec07820`
Grouped report: `Docs/researches/groups/group-004050-cf5c8ec07820_research.md`

## `sources/bpf-next/net/core/pktgen.c`
- Purpose: kernel packet-generator module exposing `/proc/net/pktgen` control files, per-CPU worker threads, and configurable packet crafting/transmission for performance testing.
- Important symbols: config lives in `struct pktgen_dev`; control files `pgctrl`, per-thread proc entries, and per-device proc entries parse commands in `pgctrl_write()`, `pktgen_thread_write()`, `pktgen_if_write()`; packet assembly is in `fill_packet_ipv4()` / `_ipv6()` plus `pktgen_finalize_skb()`; runtime loop is `pktgen_thread_worker()` calling `pktgen_xmit()`; netns lifecycle uses `pg_net_ops`.
- Dependencies/config: per-net namespace registration, netdevice notifier, procfs, kthreads, IPv4/IPv6/MPLS/VLAN/XFRM helpers, and device features like `IFF_TX_SKB_SHARING`.
- Integration role: self-contained traffic-generation tool inside the kernel for exercising device TX paths, queue selection, cloning/bursting, ranges, IMIX, and optional receive injection.
- Risks: procfs text parser is large and stateful; many options are mutually constrained (`clone_skb`, `burst`, IMIX, `F_SHARED`, xmit mode); worker/device removal relies on RCU plus thread control flags; performance-oriented sharing paths carefully manipulate skb refcounts and can be subtle.
- Study notes: useful reading order is config parsing -> `pktgen_setup_inject()` -> `mod_cur_headers()` -> `fill_packet_*()` -> `pktgen_xmit()` -> thread/netns lifecycle.
