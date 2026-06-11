# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/mmio.c

Source group: `group-002835-f703c277e84c`
Grouped report: `Docs/researches/groups/group-002835-f703c277e84c_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/mmio.c`
- Purpose: provides MMIO register maps for MT7615E/MT7663E, wraps bus register access with remapping, handles top-level IRQ/tasklet flow, and probes/registers MMIO-backed devices.
- Important symbols: `mt7615e_reg_map[]` and `mt7663e_reg_map[]` translate logical base IDs from `regs.h`; `mt7615_irq_handler()` masks interrupts and schedules `mt7615_irq_tasklet()`; `__mt7615_reg_addr()` routes high addresses through `mt7615_reg_map()`.
- Integration role: `mt7615_mmio_probe()` allocates `mt76_dev`, clones `mt7615_ops`, installs custom bus ops (`rr/wr/rmw`), requests IRQ, optionally enables MT7663 PCIe IRQs, then calls `mt7615_register_device()`.
- Dependencies: relies on `mt7615.h`, `regs.h`, `mac.h`, shared mt76 MMIO helpers, and tracepoints from `../trace.h`.
- Risks: interrupt masking/unmasking is subtle; MCU error interrupt handling diverges between MT7663 and older chips, and missed/incorrect masks would stall NAPI or suppress reset recovery.
- Study notes: read this together with `pci.c`, `soc.c`, and `pci_mac.c` to see how reset work is triggered from MCU error bits.
