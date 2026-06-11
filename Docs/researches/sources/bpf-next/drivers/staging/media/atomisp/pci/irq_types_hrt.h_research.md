# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/irq_types_hrt.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/irq_types_hrt.h`
Maps hardware IRQ bit ids into an `hrt_isp_css_irq_t` enum for host-runtime code. Values are sourced from system definitions like `HIVE_GP_DEV_IRQ_*`, and a small status enum reports controller query results. Integration role is type-safe interrupt selection across GPIO, SP/ISP/ISYS, MMU, timers, DMA, and monitors. Risk: the enum is only as correct as the imported bit macros.
