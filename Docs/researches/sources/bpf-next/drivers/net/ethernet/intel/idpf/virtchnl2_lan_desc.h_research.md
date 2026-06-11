# Research: sources/bpf-next/drivers/net/ethernet/intel/idpf/virtchnl2_lan_desc.h

Source group: `group-002512-5974e1041793`
Grouped report: `Docs/researches/groups/group-002512-5974e1041793_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/virtchnl2_lan_desc.h`
- Purpose: descriptor-format and bitfield ABI for LAN TX/RX data-path descriptors, especially RX writeback formats for single-queue base, single-queue flex, and split-queue advanced flex modes.
- Important symbols: TX descriptor ID flags in `enum virtchnl2_tx_desc_ids`; RX descriptor IDs and masks in `enum virtchnl2_rx_desc_ids` / `enum virtchnl2_rx_desc_id_bitmasks`; a large set of status/error/ptype/length masks for each descriptor layout; and the actual descriptor structs/unions such as `virtchnl2_rx_flex_desc_adv_nic_3` and `union virtchnl2_rx_desc`.
- Integration role: this header is the binary contract for the hot path. `xdp.h` explicitly relies on `struct virtchnl2_rx_flex_desc_adv_nic_3` layout when extracting RX metadata, and queue setup code elsewhere negotiates which descriptor IDs are legal via virtchnl.
- Dependencies: Linux bit helpers and the virtchnl queue-model conventions defined in `virtchnl2.h`. The file itself is pure ABI description with no behavior.
- Risks: bitfield interpretation must match hardware exactly. Several masks differ between splitq flex and singleq flex/base layouts; using the wrong parser for a queue model would silently corrupt metadata interpretation. The comments note shared descriptor ID values across queue models, so model selection is part of correct decoding.
- Study notes: focus on three things: which descriptor families exist, which bits are status vs. payload metadata, and which layout the current driver paths actually consume. For this subset, the splitq flex advanced RX layout matters most because XDP metadata helpers mirror its qword layout.
