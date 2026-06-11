# Research: sources/bpf-next/drivers/net/ethernet/google/gve/gve_desc_dqo.h

Source group: `group-002460-e8b2f7e59255`
Grouped report: `Docs/researches/groups/group-002460-e8b2f7e59255_research.md`

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_desc_dqo.h`
- Purpose: ABI for DQO TX/RX/buffer/completion descriptors and DQO metadata packing.
- Important symbols: `struct gve_tx_pkt_desc_dqo`, `gve_tx_tso_context_desc_dqo`, `gve_tx_general_context_desc_dqo`, `gve_tx_metadata_dqo`, `gve_tx_compl_desc`, `gve_rx_desc_dqo`, `gve_rx_compl_desc_dqo`; multiple `static_assert`s pin hardware sizes.
- Configuration/constants: DQO descriptor dtypes (`0xc`, `0x5`, `0x4`), buffer sizing (`GVE_TX_MAX_BUF_SIZE_DQO`, `GVE_TX_MAX_DATA_DESCS`), completion type values, `GVE_ALT_MISS_COMPL_BIT`, and `GVE_RX_BUF_THRESH_DQO` doorbell threshold.
- Dependencies: explicitly little-endian bitfields only (`#error "Only little endian supported"`); callers in DQO TX/RX paths must respect bitfield packing and generation-bit semantics.
- Integration role: core shared contract for `gve_rx_dqo.c`, `gve_buffer_mgmt_dqo.c`, and DQO TX code declared in `gve_dqo.h`.
- Risks/study notes: bitfield layout is compiler/endianness sensitive; RX completion contains mixed parsing, checksum, RSS, header-split, RSC, and timestamp state, so bugs tend to be interpretation bugs rather than allocation bugs.
