# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/usb_mac.c

Source group: `group-002838-130df36fd793`
Grouped report: `Docs/researches/groups/group-002838-130df36fd793_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/usb_mac.c`
Purpose: MT76x2U MAC-side reset/stop helpers plus crystal/XO fixups.

Important symbols/configuration: `mt76x2u_mac_fixup_xtal()` derives XO trim from EEPROM fields `MT_EE_XTAL_TRIM_{1,2}`, applies signed offset, adjusts SIFS/CC delay, initializes FCE behavior, and selects `MT_XO_CTRL7` value from NIC config; `mt76x2u_mac_reset()` initializes DMA/PBF/WMM/MAC registers and calls the XTAL fixup; `mt76x2u_mac_stop()` disables RTS retry limit, ED/40MHz blockers, waits for USB DMA/page counters/MAC idle, may pulse BBP CORE reset bits if stop stalls, then restores RTS config.

Dependencies: EEPROM getters, mt76 register helpers, device-ID helpers like `is_mt7612()`, and USB DMA status registers.

Integration role: provides the lower-level MAC lifecycle primitives used during bring-up, channel switch, suspend/resume recovery, and cleanup.

Risks: stop path polls many raw registers with magic addresses (`0x0438`, `0x0a30`, `0x0a34`) and fallback toggles BBP reset bits; if hardware semantics change, this is fragile.

Study notes: XTAL/SIFS tuning is not cosmetic; it adjusts timing/FCE behavior early and is part of a stable init baseline for the USB variant.
