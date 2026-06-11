# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/irq_local.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/irq_local.h`
Defines per-controller IRQ counts, offset layout for virtual IRQ numbering, and the full `enum virq_id` namespace. It is the logical interrupt routing contract used by host IRQ code; the main risk is dependence on many external bit-ID headers staying synchronized.
