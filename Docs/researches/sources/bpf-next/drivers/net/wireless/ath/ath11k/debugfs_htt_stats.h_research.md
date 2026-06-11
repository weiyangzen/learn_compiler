# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/debugfs_htt_stats.h

Source group: `group-002731-05b32c2f3af9`
Grouped report: `Docs/researches/groups/group-002731-05b32c2f3af9_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/debugfs_htt_stats.h`

Purpose: host-side ABI description for ath11k HTT extended statistics exposed through debugfs. This header is mostly protocol/schema: TLV tag IDs, bitfield macros, fixed-size limits, and packed structs matching firmware-emitted statistics payloads.

Important symbols/configuration:
- `enum htt_tlv_tag_t` is the central TLV namespace for TX/RX/pdev/peer/PHY/backpressure/debug stats. Tag values are part of the host/firmware contract.
- `HTT_STATS_COOKIE_*`, `HTT_STATS_MAGIC_VALUE` support request/response matching and validation.
- Many `*_MAX_*` constants size histograms and arrays; variable-length TLVs rely on request/response lengths rather than C array bounds.
- Peer stats control types are defined by `enum htt_peer_stats_req_mode` and `enum htt_peer_stats_tlv_enum`.
- Debugfs entry points are conditionally declared under `CONFIG_ATH11K_DEBUGFS`, with stubbed no-op fallbacks otherwise.

Dependencies:
- Uses kernel bitfield helpers (`GENMASK`, `BIT`, `FIELD_*` style consumers elsewhere), `DECLARE_FLEX_ARRAY`, packed structs, fixed-width integer types.
- References `struct htt_mac_addr`, `struct ath11k`, `struct ath11k_base`, and `struct sk_buff`, so it depends on broader ath11k HTT/DP type definitions.
- Several comments explicitly document firmware-side histogram semantics, so consumers must follow FW TLV length rules exactly.

Integration role:
- Shared contract between HTT stats request/response handling and debugfs formatting/parsing code.
- Supplies the layout for peer stats used by `debugfs_sta.c` when requesting `htt_peer_stats`.
- Also defines the exported debugfs HTT stats API used elsewhere in ath11k.

Risks:
- ABI fragility: tag numbers and struct layouts must stay aligned with firmware.
- Many variable-length TLVs have only comment-based expected lengths; parser bugs can cause overread/underrun if lengths are trusted incorrectly.
- Several fields pack multiple logical values into one `u32`; decoding mistakes are easy.
- The file is very broad, so it is easy to use the wrong TLV variant (`*_v1`, peer/TID variants, OFDMA/MU-MIMO expansions).

Study notes:
- Read this as a schema file, not algorithmic code.
- Track families: TX pdev, TX hwq, peer/TID, TQM, TX-DE, ring/SRNG, RX pdev/soc, PHY, sounding/TxBF.
- Comments around histogram bins and packed fields are high-value; they explain how FW expects host parsers to interpret payloads.
