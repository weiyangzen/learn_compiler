# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/isys_irq.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/isys_irq.h`
Thin umbrella include for ISYS IRQ support. It brings in `type_support.h`, `system_local.h`, and `isys_irq_public.h`, without the public/private split used elsewhere. Study note: ISYS IRQ handling appears structurally separate from the generic DLI wrapper family.
