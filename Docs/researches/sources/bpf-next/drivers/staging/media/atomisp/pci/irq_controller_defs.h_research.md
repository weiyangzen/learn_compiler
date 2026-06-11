# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/irq_controller_defs.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/irq_controller_defs.h`
Generic IRQ controller register index/alignment definitions. Names edge/mask/status/clear/enable and stream-output enable registers plus `_HRT_IRQ_CONTROLLER_REG_ALIGN`. Pure low-level MMIO contract used by HRT helpers. No logic, but wrong indices would break interrupt handling globally.
