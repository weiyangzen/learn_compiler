# Research: sources/bpf-next/drivers/net/wireless/ath/ath6kl/common.h

Source group: `group-002749-5866ec690c2a`
Grouped report: `Docs/researches/groups/group-002749-5866ec690c2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/common.h`
- Purpose: shared ath6kl constants and small common type definitions.
- Important symbols: `ATH6KL_ABI_VERSION` is the explicit firmware/driver binary-interface version marker; max frame length formulas `WMI_MAX_TX_DATA_FRAME_LENGTH` and `WMI_MAX_AMSDU_RX_DATA_FRAME_LENGTH`; packed `struct ath6kl_llc_snap_hdr`; `enum ath6kl_crypto_type`; `ath6kl_printk()` and `ath6kl_buf_alloc()` declarations.
- Dependencies: Linux netdevice headers and WMI/HTC structure sizes from other headers.
- Integration role: low-level shared vocabulary for data-path sizing, crypto enums, and ABI expectations across ath6kl source.
- Risks: size macros embed protocol-header assumptions; if dependent struct layouts change, frame sizing logic elsewhere must stay consistent.
- Study notes: `ATH6KL_ABI_VERSION` is the strongest ABI/binary-tooling clue in this subset.
