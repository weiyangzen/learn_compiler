# Research: sources/bpf-next/drivers/vfio/platform/vfio_amba.c

Source group: `group-003472-2bf297310e13`
Grouped report: `Docs/researches/groups/group-003472-2bf297310e13_research.md`

## `sources/bpf-next/drivers/vfio/platform/vfio_amba.c`
Purpose: deprecated AMBA-bus VFIO binder that adapts `struct amba_device` into `vfio_platform_device`. Important symbols are `get_amba_resource()`, `get_amba_irq()`, `vfio_amba_init_dev()`, and `vfio_amba_probe()`; the code exposes the single `adev->res`, up to `AMBA_NR_IRQS`, synthesizes a name from `periphid`, and then delegates all runtime behavior to common platform helpers. Integration is via `vfio_register_group_dev()` and AMBA driver registration with `driver_managed_dma = true`. Risks/study notes: IRQ 0 is treated as “unset” and converted to `-ENXIO`, and there is no AMBA-specific reset logic beyond whatever the common layer can find.
