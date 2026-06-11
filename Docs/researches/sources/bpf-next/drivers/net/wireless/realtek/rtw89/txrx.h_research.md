# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/txrx.h

Source group: `group-002909-46c8a525ece0`
Grouped report: `Docs/researches/groups/group-002909-46c8a525ece0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/txrx.h`
- Purpose: descriptor-layout and rate-field definition header for TX/RX on multiple chip generations, including AX-era and BE-era formats.
- Important symbols/configuration: large sets of `GENMASK`/`BIT` constants for TXWD body/info dwords and RXD dwords; inline parsers `rtw89_get_data_rate_mode()`, `rtw89_get_data_ht_mcs()`, `rtw89_get_data_mcs()`, `rtw89_get_data_nss()`, and queue selectors `rtw89_core_get_qsel()`, `rtw89_core_get_qsel_mgmt()`, `rtw89_core_get_tid_indicate()`.
- ABI/binary relevance: this file codifies on-wire/on-DMA descriptor bit layouts and several packed report structures (`rtw89_rxinfo`, `rtw89_phy_sts_hdr`, `rtw89_phy_sts_ie00`, `..._v2`, etc.). These definitions must exactly match hardware/firmware expectations.
- Dependencies: relies on `debug.h` for warnings and on chip generation fields in `rtw89_dev->chip`.
- Integration role: shared low-level vocabulary for HCI backends, RX parsers, TX descriptor builders, and PHY status decoders.
- Risks: overlapping versioned masks and reused field names make generation-specific misuse easy; many inline helpers branch on `chip_gen == RTW89_CHIP_BE`, so callers must pass the correct device context.
- Study notes: the most important divide is “legacy/AX-style” vs “BE/V1-style” descriptor encoding; the queue enums also anchor HCI implementations such as USB.
