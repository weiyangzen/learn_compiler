# Research: sources/bpf-next/arch/sparc/kernel/sbus.c

Source group: `group-000891-24f7d28d158f`
Grouped report: `Docs/researches/groups/group-000891-24f7d28d158f_research.md`

## `sources/bpf-next/arch/sparc/kernel/sbus.c`
- Purpose: UltraSPARC SBUS controller support including SYSIO IOMMU/streaming-buffer setup, interrupt mapping, SBUS64 enabling, and hardware error handlers.
- Important symbols: `sbus_set_sbus64()`, `sbus_build_irq()`, `sysio_ue_handler()`, `sysio_ce_handler()`, `sysio_sbus_error_handler()`, `sysio_register_error_handlers()`, `sbus_iommu_init()`, `sbus_init()`.
- Key behavior: programs SYSIO IOMMU and streaming buffer registers, allocates `iommu`/`strbuf` objects into `dev.archdata`, translates SBUS INOs into Linux IRQs, and registers ECC/SBUS fault interrupts.
- Dependencies/integration: depends on OF `reg`/`portid`, UPA MMIO, IOMMU common code, `request_irq()`, platform devices, and Starfire-specific hooks.
- Risks/study notes: initialization is fail-fast with `prom_halt()` on many errors; controller register offsets are hardcoded; error handlers mostly diagnose and continue rather than recover; interrupt translation tables overlap conceptually with `prom_irqtrans.c`.
