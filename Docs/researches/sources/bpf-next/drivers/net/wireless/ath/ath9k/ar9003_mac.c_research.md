# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_mac.c

Source group: `group-002756-a53b50a4ee2e`
Grouped report: `Docs/researches/groups/group-002756-a53b50a4ee2e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_mac.c`
Purpose: AR9003 MAC/descriptor runtime support: TX descriptor formatting, TX status parsing, RX descriptor parsing for EDMA, interrupt decoding, and status-ring management.

Important symbols/configuration:
- `ar9003_set_txdesc()` builds an `ar9003_txc` descriptor from `struct ath_tx_info`, including pointer checksum, buffer addresses/lengths, retry/rate series, encryption key info, aggregation fields, PAPRD chain mask, and per-chain transmit powers.
- Descriptor length varies by chip revision (`0x18` for AR9462/AR9565, otherwise `0x17`), so descriptor layout interpretation is revision-sensitive.
- `ar9003_calc_ptr_chksum()` and `ar9003_hw_set_desc_link()` maintain the hardware-required checksum over link/data/length words when chaining descriptors.
- `ar9003_hw_get_isr()` collects async/sync/MAC interrupt causes, expands beacon misc bits, handles RAC vs non-RAC chips, feeds MCI ISR handling, and flags fatal PCIe-related conditions.
- `ar9003_hw_proc_txdesc()` consumes TX status ring entries (`ah->ts_ring`), validates descriptor identity, extracts retries/RSSI/BA bitmap/error flags, and zeroes the consumed slot.
- `ath9k_hw_process_rxdesc_edma()` parses EDMA RX status into `struct ath_rx_status`, including key index, RSSI, GI/STBC/BW metadata, aggregate flags, EVM, delimiter CRC flags, decrypt-busy, and PHY/MIC/CRC/key-miss error mapping.
- `ath9k_hw_reset_txstatus_ring()` and `ath9k_hw_setup_statusring()` manage the hardware-visible TX status ring base/end addresses.

Dependencies/integration:
- Depends on descriptor/register definitions from `ar9003_mac.h` and broad ath9k helpers/macros from `hw.h`.
- Interrupt handling integrates with MCI via `ar9003_mci_get_isr()` when enabled.
- Exported RX helpers and ring setup functions are used by higher-level ath9k data path code outside this file.

Risks:
- Descriptor code is highly bitfield-dense; mistakes in first/middle/last aggregate handling or power/key flags can break DMA or on-air behavior.
- The RX parser intentionally interprets some PHY errors differently for non-last A-MPDU subframes; that nuance is easy to regress.
- TX status handling relies on `ah->ts_tail` ring discipline and clears consumed status entries in place.

Study notes:
- The most useful reading order is TX descriptor write path, then TX status readback, then RX EDMA parsing.
- Compare this file with `ar9003_mac.h` side-by-side; field names here are mostly raw register macros applied directly to packed descriptor words.
