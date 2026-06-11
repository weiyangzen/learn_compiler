# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/mac.h

Source group: `group-002763-f1b1fb13675c`
Grouped report: `Docs/researches/groups/group-002763-f1b1fb13675c_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/mac.h`
Purpose: shared MAC/descriptor contract header. It defines TX/RX status structs, queue enums/flags, descriptor layouts, descriptor bitfields, and function prototypes consumed across ath9k.

Important symbols/configuration:
- Timing/queue defaults: `INIT_AIFS`, `INIT_CWMIN`, `INIT_CWMAX`, retry defaults, FIFO thresholds.
- Public status structures: `struct ath_tx_status`, `struct ath_rx_status`, `struct ath_htc_rx_status`.
- On-wire/in-memory descriptor layout: `struct ath_desc`, `struct ar5416_desc`.
- Extensive descriptor bit masks like `AR_RxDone`, `AR_RxFrameOK`, `AR_KeyIdx`, `AR_XmitRate*`, `AR_GI`, `AR_2040`, `AR_STBC*`.
- Queue model: `enum ath9k_tx_queue`, `struct ath9k_tx_queue_info`, `enum ath9k_tx_queue_flags`.
- Rate-series helpers/macros: `set11nTries`, `set11nRate`, `set11nPktDurRTSCTS`, `set11nRateFlags`, `set11nChainSel`.

Dependencies:
- cfg80211 `enum rate_info_bw`.
- Many macros assume `SM/MS` helpers and register definitions from other ath9k headers.

Integration role:
- This is the binary-ish boundary between hardware descriptors and software parsing/programming in `mac.c`, TX, and RX code.
- Exported function declarations here define the MAC-layer surface used elsewhere in ath9k.

Risks:
- Struct packing/alignment on `ath_desc` and `ar5416_desc` is hardware-facing; any change is ABI-breaking for DMA descriptors.
- Bitfield macros are dense and easy to misuse; many encode register/descriptor semantics rather than plain constants.
- `memcpy(..., 10)` patterns elsewhere rely on the first 10 bytes of specific structs here or in related headers staying stable.

Study notes:
- Treat this as a reference map while reading `mac.c` and `recv.c`.
- The distinction between driver-level flags (`ATH9K_RXERR_*`, `ATH9K_TXERR_*`) and raw descriptor bits (`AR_*`) is important.
- `struct ath_tx_info` shows how transmit setup is staged before filling descriptors.
