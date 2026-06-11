# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/mmio.c

Source group: `group-002839-9679b648fb32`
Grouped report: `Docs/researches/groups/group-002839-9679b648fb32_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/mmio.c`
Purpose: chip-specific MMIO support layer. It defines register/offset/remap tables for MT7915, MT7916, and MT7986 variants; wraps bus read/write/RMW with remap logic; sets up WED memory/IRQ integration; and implements interrupt demultiplexing plus MMIO-side device probe.

Important symbols/configuration: `mt7915_reg`, `mt7916_reg`, `mt7986_reg` and the corresponding `*_offs` / `*_reg_map` tables capture per-chip address spaces. Access wrappers are `mt7915_rr()`, `mt7915_wr()`, `mt7915_rmw()`, and `mt7915_memcpy_fromio()`, backed by `mt7915_reg_map_l1()`, `mt7915_reg_map_l2()`, and `__mt7915_reg_remap_addr()`. IRQ flow is `mt7915_irq_handler()` plus `mt7915_irq_tasklet()`. WED setup is `mt7915_mmio_wed_init()`. Probe entry is `mt7915_mmio_probe()`.

Dependencies: depends on `mt76` MMIO/bus abstractions, DMA/NAPI helpers, WED APIs, tasklets, and tracepoints. It also uses driver callbacks implemented elsewhere such as `mt7915_queue_rx_skb()`, `mt7915_rx_check()`, `mt7915_set_channel()`, and station event hooks.

Integration role: this file is the hardware-facing substrate below the main driver logic. It hides address remapping and variant-specific register layouts from the rest of the driver, and it wires RX/TX/MCU rings into the `mt76` interrupt/NAPI model.

Risks and study notes: remapped register accesses are serialized with `reg_lock`, so any high-frequency path that misses the direct-map tables will pay locking/remap overhead. The IRQ tasklet contains a dense matrix of queue-specific conditions that differ across chip generations, so RX ring regressions are likely to surface here first. WED support is also highly variant-specific, with token bits and ring bases changing by chip family.
