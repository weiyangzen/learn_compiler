# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/usb_mcu.c

Source group: `group-002835-f703c277e84c`
Grouped report: `Docs/researches/groups/group-002835-f703c277e84c_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/usb_mcu.c`
- Purpose: implements USB-specific MCU message transport and firmware power-on/init for MT7663U.
- Important symbols: `mt7663u_mcu_send_message()` adds MCU headers, chooses endpoint (`INBAND_CMD` vs `AC_BE` for scatter firmware download), prepends length, pads to 4 bytes, and submits a bulk transfer; `mt7663u_mcu_power_on()` sends a vendor power-on request and polls firmware power state.
- Integration role: `mt7663u_mcu_init()` installs transport MCU ops, enables firmware-download routing via `MT_UDMA_TX_QSEL`, restarts/powers firmware if the device came up in `POWER_OFF`, loads firmware, disables FW-DL routing, and marks MCU running.
- Dependencies: `__mt7663_load_firmware()`, `mt7615_mcu_restart()`, and register macros from `regs.h`.
- Risks: message framing is endpoint-sensitive and length/padding-sensitive; incorrect `POWER_OFF` state handling would brick post-resume or warm-boot initialization.
- Study notes: this is the transport counterpart to `sdio_mcu.c`; the high-level MCU command set is shared, only framing and power ownership differ.
