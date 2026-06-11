# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_rx_desc.h

Source group: `group-002744-340014469737`
Grouped report: `Docs/researches/groups/group-002744-340014469737_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_rx_desc.h`
- Purpose: defines concrete RX descriptor formats for QCN9274/WCN7850/QCC2072 and the bitfield maps for MPDU-start/MSDU-end TLVs.
- Important symbols: `enum rx_desc_decrypt_status_code`, `struct rx_mpdu_start_qcn9274`, `struct rx_msdu_end_qcn9274`, compact-mask pairs `QCN9274_*_WMASK`, `struct hal_rx_desc_wcn7850`, `struct hal_rx_desc_qcc2072`, and top-level `struct hal_rx_desc`.
- Dependencies: relies on Linux endian/bitfield/mac80211 types such as `ETH_ALEN`; descriptor formats are consumed by chip-specific parsers like `hal_wcn7850.c`.
- Integration role: this is the raw descriptor ABI for RX completion parsing. The compact/full variants let higher layers support multiple hardware descriptor layouts behind a common union.
- Risks: comments explicitly state compact structs are tied to mask values, but there are no visible static assertions enforcing synchronization. Any mask drift silently corrupts parsing. The file is also dense with semantic flags, so endianness or field-width mistakes would be hard to diagnose.
- Study notes: the long comment blocks are effectively the hardware field documentation. For behavior analysis, map helper accessors in chip files back to `INFO*` masks here.
