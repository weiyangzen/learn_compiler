# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/trx.c

Source group: `group-002872-7f9dad40de04`
Grouped report: `Docs/researches/groups/group-002872-7f9dad40de04_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/trx.c`
Purpose: descriptor construction/parsing and RX PHY-stat translation for RTL8192SE PCI TX/RX.

Important symbols/configuration:
- `_rtl92se_map_hwqueue_to_fwqueue()` maps mac80211 traffic to firmware queue selectors, including the EAPOL priority-7 quirk.
- `_rtl92se_query_rxphystatus()` decodes CCK vs OFDM/HT PHY reports into RSSI, EVM, signal quality, and per-path metrics.
- `rtl92se_rx_query_desc()` parses RX descriptors into `rtl_stats` and `ieee80211_rx_status`, including robust-management decryption handling.
- `rtl92se_tx_fill_desc()` builds normal TX descriptors: rate, bandwidth, RTS/CTS, security type, aggregation, DMA buffer address.
- `rtl92se_tx_fill_cmddesc()` builds firmware-download and H2C command descriptors.
- `rtl92se_set_desc()`, `rtl92se_get_desc()`, `rtl92se_tx_polling()` are generic descriptor access helpers used by the PCI layer.

Dependencies:
- Consumes rtlwifi descriptor accessor macros/functions from `trx.h`/other local headers.
- Depends heavily on mac80211 frame helpers and rtlwifi signal-processing helpers.

Integration role: this file is the hardware-facing packet ABI layer between mac80211 packets and RTL8192SE DMA rings.

Risks:
- DMA mappings are created here; unmap lifecycle is elsewhere and must stay matched.
- TX short-gi/short-preamble code sets `tx_short` to `0` when enabled, which is surprising and worth verifying against descriptor semantics.
- RX signal math is chipset-specific and empirical; changes here can affect roaming/rate control without obvious functional failures.
- `set_desc`/`get_desc` only handle a small subset of descriptor fields and warn on others.

Study notes: study descriptor field helpers together with `reg.h` queue bits and any descriptor layout macros in unseen headers; this is protocol/ABI-critical code.
