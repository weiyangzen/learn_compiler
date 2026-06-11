# Research: sources/bpf-next/drivers/vfio/platform/vfio_platform_irq.c

Source group: `group-003472-2bf297310e13`
Grouped report: `Docs/researches/groups/group-003472-2bf297310e13_research.md`

## `sources/bpf-next/drivers/vfio/platform/vfio_platform_irq.c`
Purpose: VFIO IRQ plumbing for platform devices using eventfds and `vfio_virqfd`. Important symbols are `vfio_platform_set_irqs_ioctl()`, `vfio_platform_irq_init()`, `vfio_platform_mask/unmask()`, and the two handlers `vfio_irq_handler()` / `vfio_automasked_irq_handler()`. Integration is with the common ioctl path and per-device `vfio_platform_irq` array; level-triggered IRQs are marked maskable+automasked and requested with `IRQF_NO_AUTOEN`. Risks/study notes: request failures are stored in `irqs[i].name` as `ERR_PTR()` and surfaced later on `SET_IRQS`, which keeps init permissive but makes runtime failure mode indirect; only single-count IRQ operations are supported.
