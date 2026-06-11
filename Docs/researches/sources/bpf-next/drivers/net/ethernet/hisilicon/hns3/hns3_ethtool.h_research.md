# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3_ethtool.h

Source group: `group-002465-eaf80bd85706`
Grouped report: `Docs/researches/groups/group-002465-eaf80bd85706_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3_ethtool.h`
- Purpose: small support header for ethtool-facing metadata types used only by the HNS3 ethtool implementation.
- Important symbols: `struct hns3_stats` pairs a printable stat name with an offset into ring/hardware stat storage; `struct hns3_sfp_type` models the leading EEPROM bytes used to classify module type; `struct hns3_pflag_desc` maps private flag names to handlers; `struct hns3_ethtool_link_ext_state_mapping` translates firmware status codes into ethtool link-ext states; `struct hns3_ring_param` bundles old/new ring settings during ringparam changes.
- Dependencies/integration: includes standard ethtool and netdevice headers only; it is consumed by `hns3_ethtool.c` and has no standalone logic.
- Risks: `stats_offset`-based access assumes the struct layouts referenced in `hns3_ethtool.c` stay stable; if `ring_stats` or `hns3_enet_ring` layout changes, the corresponding stat table definitions must be updated carefully.
- Study notes: this file is mostly schema. Its value is in making the offset-table-driven ethtool code readable and centralizing a few translation structs.
