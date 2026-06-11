# Research: sources/bpf-next/include/net/gro.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/gro.h`
- Purpose: central Generic Receive Offload state and helper logic for protocol GRO implementations.
- Important symbols: `struct napi_gro_cb` stores per-skb GRO state; helpers cover recursion limiting, header access/pull, checksum validation/conversion, remote-checksum adjustment, flush decisions, and batch delivery.
- Dependencies/integration: tightly coupled to `sk_buff`, NAPI `gro_node`, IPv4/IPv6 checksum helpers, and indirect-call GRO protocol entry points.
- Risks/study notes: this is highly stateful code using `skb->cb`; checksum correctness depends on `csum_valid`, `csum_cnt`, and `gro_remcsum_start` invariants; recursion is capped at `GRO_RECURSION_LIMIT` and forces flush on overflow.
