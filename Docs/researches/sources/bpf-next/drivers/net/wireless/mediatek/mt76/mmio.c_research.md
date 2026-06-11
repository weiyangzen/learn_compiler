# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mmio.c

Source group: `group-002833-9c79c64bf2f9`
Grouped report: `Docs/researches/groups/group-002833-9c79c64bf2f9_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mmio.c`
Purpose: MMIO bus backend for `mt76`. It provides register read/write/rmw/copy operations, reg-pair helpers, IRQ-mask updates, and installs the `MT76_BUS_MMIO` bus ops table into `dev->bus`.

Important symbols/configuration: `mt76_mmio_rr`, `mt76_mmio_wr`, `mt76_mmio_rmw`, `mt76_mmio_write_copy`, `mt76_mmio_read_copy`, `mt76_set_irq_mask`, `mt76_mmio_init`. Dependencies: Linux `readl`/`writel`, tracepoints (`trace_reg_rr`, `trace_reg_wr`), and optional WED IRQ masking (`mtk_wed_device_active`).

Risks/study notes: copy helpers round length up to 4 bytes and do unaligned LE loads/stores, so callers must provision buffers accordingly. IRQ mask updates are serialized by `dev->mmio.irq_lock`; mixed WED/non-WED operation changes which hardware entity actually receives the mask.
