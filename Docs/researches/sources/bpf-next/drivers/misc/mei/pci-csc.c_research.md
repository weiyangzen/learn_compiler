# Research: sources/bpf-next/drivers/misc/mei/pci-csc.c

Source group: `group-002308-daba3d22370e`
Grouped report: `Docs/researches/groups/group-002308-daba3d22370e_research.md`

## `sources/bpf-next/drivers/misc/mei/pci-csc.c`
- Purpose: PCI transport driver for MEI on CSC platforms, with only HECI2 exposed from a device containing both HECI1 and HECI2.
- Important symbols: `MEI_CSC_HECI2_OFFSET`, `mei_csc_probe()`, `mei_csc_read_fws()`, suspend/runtime-PM callbacks, `mei_csc_pm_ops`.
- Dependencies: MEI core (`mei_dev.h`), ME hardware backend helpers (`client.h`, `hw-me-regs.h`, `hw-me.h`), PCI, DMA API, runtime PM, IRQ threading.
- Integration role: allocates/initializes a `mei_device` via `mei_me_dev_init()`, points backend MMIO at BAR0 + `0x1000`, registers with MEI core, installs ME IRQ handlers, and drives start/stop/restart.
- Runtime PM model: unlike `pci-me.c`, runtime suspend just marks `hw->pg_state = MEI_PG_ON`; runtime resume clears it and directly invokes `mei_me_irq_thread_handler()` to drain deferred work.
- Risks: firmware handshake failure is explicitly tolerated after registration so sysfs FW-status access survives; teardown ordering around IRQ vectors, `mei_deregister()`, and PM state must stay aligned; the resume path assumes threaded IRQ handler is safe to call manually.
- Study notes: compare with `pci-me.c` for a newer/simpler platform backend; CSC uses `guard()`/`scoped_guard()` cleanup helpers and `pci_alloc_irq_vectors()` instead of legacy MSI toggling.
