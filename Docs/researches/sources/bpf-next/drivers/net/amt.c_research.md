# Research: sources/bpf-next/drivers/net/amt.c

Source group: `group-002351-f113dbe56b93`
Grouped report: `Docs/researches/groups/group-002351-f113dbe56b93_research.md`

## `sources/bpf-next/drivers/net/amt.c`
- **Purpose:** Implements the AMT virtual network device and full gateway/relay control/data-plane logic for Automatic Multicast Tunneling, including IGMP/MLD translation, UDP encapsulation, tunnel bookkeeping, and rtnetlink creation.
- **Important symbols/configuration:** `amt_wq`; source/group/tunnel state machines; string tables for status/type/action debugging; RX/TX handlers such as `amt_dev_xmit()`, `amt_rcv()`, `amt_send_*()`; netlink attributes `IFLA_AMT_*`; `amt_link_ops`; device notifier; `late_initcall(amt_init)`.
- **Dependencies:** Deeply tied to IPv4/IPv6 multicast internals, IGMP/MLD parsing, UDP tunnel sockets, GRO cells, rtnetlink, workqueues, RCU, siphash-based tunnel MAC validation, and `uapi/linux/amt.h` / `net/amt.h`.
- **Integration role:** Exposes an `amt` rtnl link kind layered over an Ethernet `stream_dev`. In gateway mode it discovers a relay, requests service, forwards membership updates, and decapsulates multicast data. In relay mode it accepts discovery/request traffic, tracks per-gateway tunnels/groups/sources, generates membership queries, and forwards multicast data selectively.
- **Risks:** This file is state-machine-heavy and concurrency-heavy: RCU lists, delayed works, per-tunnel/group/source timers, and event queues interact extensively. Validation paths are strict but spread across many handlers. Several code points deserve careful auditing: `amt_request_handler()` copies from `tunnel->key` into local `key` before `tunnel->key` is initialized, which looks like dead or suspicious code; `amt_dev_xmit()` increments `tx_dropped` on the `unlock:` path after non-error forwarding cases; MLDv1 leave uses IPv4 source extraction from `ip_hdr(skb)` for a v6 path, which looks inconsistent with nearby IPv6 handling.
- **Study notes:** Best read in layers: rtnl creation/open/stop first, then AMT message send/receive paths, then group/source filter transitions. The large comment blocks map directly to RFC state-transition logic and are the core of multicast membership processing.
