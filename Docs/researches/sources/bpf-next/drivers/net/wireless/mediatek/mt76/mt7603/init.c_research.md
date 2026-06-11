# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/init.c

Source group: `group-002833-9c79c64bf2f9`
Grouped report: `Docs/researches/groups/group-002833-9c79c64bf2f9_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/init.c`
Purpose: MT7603 hardware bring-up/registration. It defines `mt7603_drv_ops`, initializes TMAC templates, DMA scheduler, PHY/MAC registers, LED callbacks, regulatory notifier, TX power defaults, and wraps bus ops with chip-specific register remapping before calling generic `mt76_register_device`.

Important symbols/configuration: `mt7603_drv_ops`, `mt7603_init_hardware`, `mt7603_dma_sched_init`, `mt7603_phy_init`, `mt7603_mac_init`, `mt7603_register_device`, `mt7603_unregister_device`. Dependencies: EEPROM, DMA, MCU, MAC helpers, generic registration flow, optional LED support.

Risks/study notes: this file is dense with magic register programming; much of the device ABI is encoded only as constants and write ordering. `dev->mt76.bus` is replaced with wrapped `rr/wr/rmw` callbacks after saving original `bus_ops`, so later register access semantics differ from raw bus semantics.
