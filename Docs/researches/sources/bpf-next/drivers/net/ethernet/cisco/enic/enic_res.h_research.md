# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_res.h

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_res.h`
Purpose: ENIC resource constants plus inline helpers for encoding WQ/RQ descriptors and public declarations for resource-management entry points.
Important symbols/configuration: queue sizing limits (`ENIC_MIN_*`, `ENIC_MAX_*`), MTU bounds, filter-count constants, and `ENIC_SETTING(enic, f)` for testing `vnic_enet_config.flags`. Inline helpers `enic_queue_wq_desc_*()` specialize WQ descriptor setup for plain send, checksum, L4 checksum, and TSO; `enic_queue_rq_desc()` encodes receive descriptors and posts them.
Dependencies/integration: wraps `wq_enet_desc_enc()`, `rq_enet_desc_enc()`, `vnic_wq_post()`, and `vnic_rq_post()`. Consumers are higher TX/RX paths that want simple descriptor emission APIs.
Risks: helpers hardcode `desc_skip_cnt = 1`, `compressed_send = 0`, and mostly `cq_entry = eop`; advanced hardware features beyond that model would need other paths. `ENIC_SETTING()` assumes config flags are already loaded.
Study notes: this header is the small but important ABI bridge between skb/page state and the wire-format descriptors defined in `wq_enet_desc.h` and `rq_enet_desc.h`.
