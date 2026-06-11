# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/mmio.c

Source group: `group-002844-ae85cbdc5cf0`
Grouped report: `Docs/researches/groups/group-002844-ae85cbdc5cf0_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/mmio.c`
- Purpose: MMIO backend for register access, address remapping, WED offload setup, interrupt handling, and driver probe-time bus initialization for the mt7996 family.
- Important symbols/configuration: `wed_enable` module param gates WED attach; `mt7996_reg_base`, `mt7996_offs`, `mt7992_offs`, `mt7990_offs`, `mt7996_reg_map`, and `mt7990_reg_map` define chip-specific logical->mapped register layouts; `mt7996_rr/wr/rmw()` override bus ops with remap-aware accessors.
- Remap logic: `__mt7996_reg_addr()` resolves statically mapped windows; misses fall back to `__mt7996_reg_remap_addr()`, which selects L1/L2/CBTOP remap paths based on address range and chip type. `reg_lock` serializes remap window reuse, so any access outside static windows is shared-state sensitive.
- WED integration: under `CONFIG_NET_MEDIATEK_SOC_WED`, `mt7996_mmio_wed_init()` populates `mtk_wed_device` ring addresses, interrupt bits, queue sizes, token ranges, RRO capabilities, and reset callbacks. There is substantial split logic for primary vs secondary HIF and for mt7996 vs mt7992/mt7990 queue numbering.
- IRQ path: `mt7996_irq_handler()` masks interrupts and schedules `mt7996_irq_tasklet()`. The tasklet reads IRQ status from WED or PCIe CSR, disables RX/TX-done sources, schedules NAPI per RX queue, and triggers reset on MCU command/WDT errors. `mt7996_rx_poll_complete()` reenables queue interrupts or NPU IRQs.
- Probe/init role: `mt7996_mmio_probe()` allocates the `mt76` device, installs driver ops, calls `mt7996_mmio_init()` to pick maps and wrap bus ops, and sets up the IRQ tasklet. It is the MMIO half consumed later by PCI probe.
- Risks: register maps are dense and chip-specific; a single wrong offset or queue index can corrupt unrelated hardware state. Dual-HIF and WED paths duplicate many offsets with subtle differences. Remap correctness depends on address classification ranges, so this file is central when debugging strange register reads/writes.
