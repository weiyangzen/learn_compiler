# Research: sources/bpf-next/arch/sparc/kernel/prom_irqtrans.c

Source group: `group-000891-24f7d28d158f`
Grouped report: `Docs/researches/groups/group-000891-24f7d28d158f_research.md`

## `sources/bpf-next/arch/sparc/kernel/prom_irqtrans.c`
- Purpose: firmware interrupt-specifier translation for multiple SPARC host bridges and virtual interrupt domains.
- Important symbols: controller-specific builders/init functions such as `psycho_irq_build()`, `sabre_irq_build()`, `schizo_irq_build()`, `pci_sun4v_irq_build()`, `fire_irq_build()`, `sbus_of_build_irq()`, `central_build_irq()`, `sun4v_vdev_irq_build()`, and dispatcher `irq_trans_init()`.
- Key behavior: converts device-tree `ino`/`reg` data into `imap`/`iclr` register addresses for `build_irq()`, and installs controller-specific pre-handlers where DMA ordering requires it (`sabre_wsync_handler()`, `tomatillo_wsync_handler()`).
- Dependencies/integration: depends on OF `model`/`compatible`/`reg` properties, platform devices, `sun4v_build_irq()`, `irq_install_pre_handler()`, and controller register layouts.
- Risks/study notes: register offsets and `reg[]` index use are highly hardware-specific; some invalid mappings halt the machine; SYSIO/SBUS mapping tables duplicate logic also found in `sbus.c`, so drift is a maintenance risk.
