# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/usb_mcu.c

Source group: `group-002838-130df36fd793`
Grouped report: `Docs/researches/groups/group-002838-130df36fd793_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/usb_mcu.c`
Purpose: USB firmware transport for ROM patch and main firmware download, plus final MCU radio/function enable.

Important symbols/configuration: fixed offsets `MT76U_MCU_{ILM,DLM,ROM_PATCH}_OFFSET`; small class/vendor control payload helpers `mt76x2u_mcu_load_ivb()`, `...enable_patch()`, `...reset_wmt()`; `mt76x2u_mcu_load_rom_patch()` optionally takes a hardware semaphore, checks already-patched status, requests `MT7662_ROM_PATCH`, enables USB DMA/FCE, sends patch payload, enables/reset WMT, and polls patch-ready bit; `mt76x2u_mcu_load_firmware()` validates firmware header lengths, logs versions, resets MCU, enables FCE, loads ILM/DLM, starts IVB, and records ethtool fw version.

Dependencies: Linux firmware API, USB vendor/class requests via mt76 USB core, firmware/patch header structs from shared mt76x02 code, and register-based handshake bits.

Integration role: transport-specific firmware loader required before higher-level MCU commands and full hardware init can proceed.

Risks: payload sizes and offsets are ABI-critical; ROM patch path differs by silicon revision (`MT76XX_REV_E3`) and protection mode; failure handling releases firmware and semaphore but leaves partially configured DMA/FCE state.

Study notes: the repeated FCE/USB-DMA setup explains how firmware data is tunneled over USB before the main data path is live.
