# Research: sources/bpf-next/drivers/misc/genwqe/card_base.c

Source group: `group-002303-2c595d534865`
Grouped report: `Docs/researches/groups/group-002303-2c595d534865_research.md`

## `sources/bpf-next/drivers/misc/genwqe/card_base.c`
- Purpose: core PCI driver for GenWQE cards, covering device discovery, MMIO setup, card start/stop, health monitoring, recovery/reset flows, SR-IOV configuration, and module registration.
- Important symbols: PCI ID table `genwqe_device_table`, allocator `genwqe_dev_alloc()`, lifecycle `genwqe_start()` / `genwqe_stop()`, recovery helpers `genwqe_bus_reset()`, `genwqe_recover_card()`, `genwqe_platform_recovery()`, `genwqe_reload_bistream()`, and health thread `genwqe_health_thread()`.
- Dependencies/config: PCI core, AER callbacks, debugfs/class registration, service-layer helpers from other GenWQE objects (`genwqe_setup_service_layer()`, `genwqe_device_create()`, FFDC readers, DDCB queue code), and `CONFIG_GENWQE_PLATFORM_ERROR_RECOVERY`.
- Integration role: probe allocates `struct genwqe_dev`, maps BAR0, reads card IDs, starts the service layer and char device, then launches a PF-only health thread; remove/error handlers tear down services and attempt restart or PCI recovery as appropriate.
- Risks: many failures are normalized to `-EIO`, which obscures root cause; the health thread uses raw MMIO polling and can race with fatal hardware disappearance, so recovery paths are intentionally defensive and can stop the device permanently; global `genwqe_devices[]` is a simple slot array with no explicit global lock in visible code.
- Study notes: “privileged” mode is detected dynamically by register accessibility, not just PF/VF identity; PF-only logic includes FFDC capture, trap control, job-timeout programming, and SR-IOV timeout setup for VFs.
