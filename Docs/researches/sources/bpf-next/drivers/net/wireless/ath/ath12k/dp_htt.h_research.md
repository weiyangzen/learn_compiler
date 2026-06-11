# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_htt.h

Source group: `group-002739-7714c6e2729e`
Grouped report: `Docs/researches/groups/group-002739-7714c6e2729e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/dp_htt.h`
- Purpose: HTT wire-format header for ath12k DP. It defines H2T/T2H message types, bitfields, ring identifiers, RX/TX filter encodings, PPDU stats TLVs, MLO offset messages, and extended-stats request structures.
- Important symbols: HTT metadata masks (`HTT_TCL_META_DATA_*`), message enums (`enum htt_h2t_msg_type`, `enum htt_t2h_msg_type`), SRNG setup structs, `struct htt_rx_ring_tlv_filter`, `struct htt_tx_ring_tlv_filter`, PPDU stats structs (`htt_ppdu_stats_*`), and `struct htt_ext_stats_cfg_cmd`.
- Dependencies/config: consumed directly by `dp.c`, `dp_htt.c`, and `debugfs_htt_stats.h`. The header assumes Linux endian/bitfield helpers and ath12k/HAL constants from included headers.
- Integration role: ABI contract for both control-plane setup and telemetry. `dp_htt.c` is the main implementation consumer, while `debugfs_htt_stats.h` extends the ext-stats half of the protocol.
- Risks/study notes: the file is dense with overloaded fields and strict little-endian bit layouts, so parser/encoder mistakes are easy. There are visible maintenance smells: duplicated macro names for TX ring selection fields, several `FLASG` typos in macro names, and semantics like overloaded `pdev_id` that vary by ring/message type.
