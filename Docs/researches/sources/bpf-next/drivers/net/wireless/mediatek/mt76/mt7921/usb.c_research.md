# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/usb.c

Source group: `group-002841-86e58d019b81`
Grouped report: `Docs/researches/groups/group-002841-86e58d019b81_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/usb.c`
- Purpose: USB transport driver for MT7921U, including device match table, probe/remove hooks, MCU transport, reset flow, and suspend/resume.
- Important symbols/deps: `mt7921u_mcu_send_message()` selects a USB endpoint based on command type and transmits via `mt76u_bulk_msg()`; `mt7921u_probe()` allocates the `mt76` device, installs USB/MMIO-style ops, powers on, allocates MCU/data queues, initializes DMA, and registers the device; `mt7921u_mac_reset()` stops RX/TX, resets WFSYS, reruns firmware/eeprom/mac init, and restarts.
- Integration/risk/study: This is the USB HIF wiring layer that binds shared `mt7921` logic to `mt76u` helpers and exported `mt792xu_*` routines. Probe does a `usb_reset_device()`, and resume uses a small polling loop over firmware suspend bits before deciding whether DMA reinit is needed.
