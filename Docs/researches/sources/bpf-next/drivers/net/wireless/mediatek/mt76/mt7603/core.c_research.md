# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/core.c

Source group: `group-002833-9c79c64bf2f9`
Grouped report: `Docs/researches/groups/group-002833-9c79c64bf2f9_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/core.c`
Purpose: MT7603 interrupt/core MMIO glue. It re-enables RX interrupts after poll completion, handles top-level IRQ demux for MAC/TX/RX events, schedules NAPI/tasklets, and implements register remapping via `MT_MCU_PCIE_REMAP_2`.

Important symbols/configuration: `mt7603_irq_handler`, `mt7603_rx_poll_complete`, `mt7603_reg_map`. Integration role: bridges the generic `mt76` NAPI/IRQ model to MT7603 register layout and interrupt bits.

Risks/study notes: IRQ handler depends on `MT76_STATE_INITIALIZED` and current `irqmask`; missed mask/state alignment would silently drop work. `mt7603_reg_map` mutates a remap register before access, so callers must treat remapped register access as serialized hardware state, not a pure address calculation.
