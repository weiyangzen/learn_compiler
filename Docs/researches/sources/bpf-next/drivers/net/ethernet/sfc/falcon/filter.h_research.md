# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/filter.h

Source group: `group-002640-014b7d991b8f`
Grouped report: `Docs/researches/groups/group-002640-014b7d991b8f_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/filter.h`
Purpose: compact hardware-filter specification API shared across Falcon-family filter implementations.

Important symbols/configuration: `enum ef4_filter_match_flags` encodes supported match dimensions; `enum ef4_filter_priority` defines software replacement policy; `enum ef4_filter_flags` separates RX/TX plus RSS/scatter/override behavior. `struct ef4_filter_spec` is the core 64-byte description, with a packed bitfield header and aligned VLAN fields so match values can be hashed efficiently. Sentinel constants include `EF4_FILTER_RSS_CONTEXT_DEFAULT`, `EF4_FILTER_RX_DMAQ_ID_DROP`, and `EF4_FILTER_VID_UNSPEC`.

Dependencies/integration role: included from `net_driver.h`, so it becomes part of the generic NIC type/filter operation interface. The inline builders (`ef4_filter_init_rx/tx`, `ef4_filter_set_ipv4_local/full`, `ef4_filter_set_eth_local`, `ef4_filter_set_uc_def`, `ef4_filter_set_mc_def`) are the canonical way for higher layers to construct filter requests before passing them to NIC-specific `filter_insert` logic.

Risks: supported match combinations differ by NIC generation, but this header only describes the superset; invalid combinations are left for implementation-time rejection. The header also relies on broader include context for helpers like `memset`, `ether_addr_copy`, and `-EINVAL`, so it is not strongly self-contained.

Study notes: the bitfield packing and fixed 64-byte size matter because filter tables and software bookkeeping likely depend on hashable/stable layout. Default unicast/multicast filters are represented via `EF4_FILTER_MATCH_LOC_MAC_IG`, not normal MAC matching.
