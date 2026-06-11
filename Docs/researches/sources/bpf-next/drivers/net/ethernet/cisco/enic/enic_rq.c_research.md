# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_rq.c

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_rq.c`
Purpose: ENIC receive completion handling for page-pool-backed RQs, including CQ decode, checksum/RSS/VLAN propagation into `skb`, error accounting, and NAPI GRO delivery.
Important symbols/configuration: `enic_rq_cq_desc_dec()` decodes 16/32/64-byte CQ layouts and uses `rmb()` after reading `type_color`. `cq_enet_rq_desc_dec()` extracts packet metadata from the common first 15 bytes. `enic_rq_set_skb_flags()` sets `skb_set_hash()`, `CHECKSUM_UNNECESSARY`, `csum_level`, and VLAN accel tags, with VXLAN/encap handling keyed off `enic->vxlan.patch_level`. `enic_rq_alloc_buf()` allocates/reuses page-pool pages and posts RQ descriptors. `enic_rq_cq_service()` walks CQ entries until color flips or budget is met.
Dependencies/integration: depends on `vnic_rq`, `vnic_cq`, page pool APIs, NAPI/GRO, CQ descriptor formats from `cq_enet_desc.h`, and ENIC stats/layout from `enic.h`.
Risks: CQ decode `switch` has no default case; invalid `enic->ext_cq` would leave outputs undefined. RX processing only handles successful single-packet `eop && bytes_written > 0`; other shapes are treated as truncation. Static locals in `gmac` do not apply here, but this file still assumes one completion corresponds to one page-backed fragment chain. VXLAN interpretation is patch-level specific and tightly coupled to firmware semantics.
Study notes: the memory-ordering comment around color-bit reads is critical; the driver relies on hardware writing color last and software treating it as the completion-validity latch.
