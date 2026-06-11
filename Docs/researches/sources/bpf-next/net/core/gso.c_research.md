# Research: sources/bpf-next/net/core/gso.c

Source group: `group-004048-0d449f8275ac`
Grouped report: `Docs/researches/groups/group-004048-0d449f8275ac_research.md`

## `sources/bpf-next/net/core/gso.c`
Purpose: Generic Segmentation Offload dispatch and segment-size validation helpers. Important symbols: `skb_eth_gso_segment()` and `skb_mac_gso_segment()` locate protocol-specific `gso_segment` callbacks in `net_hotdata.offload_base`; `__skb_gso_segment()` performs checksum/headroom preparation, partial-GSO feature filtering, and main segmentation dispatch; `skb_gso_validate_network_len()` / `skb_gso_validate_mac_len()` use `skb_gso_size_check()` with helpers that compute per-segment transport/network/MAC lengths, including `GSO_BY_FRAGS`. Dependencies/config: tied to skb checksum semantics, GSO feature bits, offload callback registration, and protocol header layout helpers from GRO/GSO infrastructure. Integration role: shared segmentation entry point for TX and some RX/OVS paths before hardware/software transmit. Risks/study notes: the `tx_path` checksum policy differs from RX-like callers; partial GSO is only preserved when it avoids extra work; `GSO_BY_FRAGS` handling is special-cased and easy to misunderstand if reasoning purely from `gso_size`.
