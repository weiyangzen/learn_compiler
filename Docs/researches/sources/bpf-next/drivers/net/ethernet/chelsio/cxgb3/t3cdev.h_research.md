# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/t3cdev.h

Source group: `group-002431-156ab68b6a42`
Grouped report: `Docs/researches/groups/group-002431-156ab68b6a42_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/t3cdev.h`
- Purpose: small public interface for Chelsio T3 offload devices and their clients.
- Important symbols/configuration: `enum t3ctype` distinguishes chip revisions; `struct t3cdev` exposes identity (`name`, `type`, `lldev`), callbacks (`send`, `recv`, `ctl`, `neigh_update`), and protocol-layer attachment points (`l2opt`, `l3opt`, `l4opt`, `ulp`, `ulp_iscsi`).
- Dependencies: Linux list, atomic, netdevice, procfs, sk_buff, and neighbour types.
- Integration role: `sge.c` offload paths hand packets into `t3cdev.recv()` in bundles and use `t3cdev` as the offload-facing façade rather than talking to clients directly.
- Risks: ownership and lifetime rules are not encoded in this header; batching semantics for `recv(struct sk_buff **skb, int n)` are implicit, so caller/callee agreement matters.
- Study notes: treat this as the boundary object between cxgb3 NIC code and external offload consumers. The visible datapath mainly exercises `recv()` and queue selection around it.
