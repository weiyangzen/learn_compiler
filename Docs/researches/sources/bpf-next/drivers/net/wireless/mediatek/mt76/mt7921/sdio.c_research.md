# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/sdio.c

Source group: `group-002840-f115b285828f`
Grouped report: `Docs/researches/groups/group-002840-f115b285828f_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/sdio.c`
- Purpose: SDIO transport driver for MT7921/7902, handling probe/remove, interrupt parsing, worker integration, queue allocation, and SDIO suspend/resume.
- Important symbols: SDIO ID table, `mt7921s_txrx_worker()`, `mt7921s_parse_intr()`, `mt7921s_probe()`, `mt7921s_suspend()/resume()`.
- Dependencies: MMC/SDIO core, mt76 SDIO framework, common MT7921 ops, and SDIO-specific MCU/PM/reset helpers referenced through `hif_ops`.
- Integration role: provides the non-MMIO transport backend that still reuses the common MT7921 mac80211/MCU core.
- Risks: suspend waits for TX queues to empty and assumes SDIO bus idleness; interrupt parser trusts fixed on-wire layout sizes and validates only count bounds; PM references must balance around the custom `txrx_worker`.
- Study notes: compare with `pci.c` to see the transport abstraction boundary: common core is reused, but queue setup, interrupt ingestion, and PM behavior differ substantially.
