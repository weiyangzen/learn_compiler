# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/isys_irq_public.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/isys_irq_public.h`
Public ISYS IRQ-controller API with state get/dump, register access, and status-enable. It depends on `isys_irq_global.h`/`local.h` rather than the generic wrapper pattern. Risk: since the file is thin and always extern-declared, hardware semantics and locking must be understood from the implementation side.
