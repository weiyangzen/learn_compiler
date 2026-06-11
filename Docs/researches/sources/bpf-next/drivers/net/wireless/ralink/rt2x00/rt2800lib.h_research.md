# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800lib.h

Source group: `group-002851-ef5272f6c5c8`
Grouped report: `Docs/researches/groups/group-002851-ef5272f6c5c8_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800lib.h`
- Purpose: common RT2800-family interface header, defining per-device private state, bus-specific ops indirection, and the public entry points implemented across PCI/MMIO, USB, and SoC variants.
- Important symbols: `WCID_START/WCID_END/STA_IDS_SIZE` encode usable hardware WCID space; `struct rt2800_drv_data` stores calibration state, TBTT skew workaround state, A-MPDU factors, and WCID-to-STA mapping; `struct rt2800_ops` abstracts register, EEPROM, firmware, TXWI, and DMA-done handling.
- Dependencies: tightly coupled to `struct rt2x00_dev`, queue types, mac80211 types (`ieee80211_sta`, `ieee80211_hw`, keys, survey, AMPDU params), and lower-level RT2800 implementation in `rt2800.h/.c`.
- Integration role: bus drivers populate `rt2800_ops`; generic RT2800 code calls the inline wrappers here so shared logic does not care whether transport is MMIO or USB.
- Risks: WCID range comments imply hardware/beacon-buffer aliasing; wrong index use can corrupt key/STA mapping. Indirect ops assume `rt2x00dev->ops->drv` is valid and correctly typed.
- Study notes: this file is the best map of the RT2800 feature surface; follow declarations like `rt2800_write_tx_data`, `rt2800_process_rxwi`, and `rt2800_enable_radio` into shared implementation to understand the actual MAC/PHY programming.
