# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/xmit.h

Source group: `group-002781-d3a530675995`
Grouped report: `Docs/researches/groups/group-002781-d3a530675995_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/xmit.h`
Purpose: ABI-facing header for `b43` TX/RX metadata and helper conversions used by firmware-facing transmit/receive code.  
Important symbols/configuration: packed PLCP structs, large packed `struct b43_txhdr` with three firmware layout unions, `struct b43_txstatus`, `struct b43_rxhdr_fw4`, and dense bit definitions for MAC/PHY control words and RX status decoding; `b43_txhdr_size()` selects size by firmware header format.  
Dependencies/integration: depends on `main.h` and mac80211 types; consumed directly by `xmit.c` and transport backends that DMA/PIO firmware headers; key-index conversion helpers (`b43_kidx_to_fw/raw`) encode a firmware API revision split.  
Risks/study notes: structure packing and field order are hardware/firmware ABI critical; wrong `hdr_format` or key-index API choice will corrupt TX/RX interpretation; the helper private TX info piggybacks inside `ieee80211_tx_info::rate_driver_data`, so size assumptions are compile-time enforced.
