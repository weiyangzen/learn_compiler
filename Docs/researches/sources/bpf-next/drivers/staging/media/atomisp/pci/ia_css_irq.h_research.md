# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_irq.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_irq.h`
Public interrupt API spanning interrupt type enums, deprecated hardware-specific IRQ bit definitions, receiver error bits, `struct ia_css_irq`, and helpers for translation, RX error get/clear, and enable/disable. Integration-wise it bridges raw hardware interrupt state to CSS concepts, but several comments explicitly call large parts deprecated/non-portable. Risk: the docs describe richer interrupt translation than the visible `ia_css_irq_translate(unsigned int *info)` signature suggests, so callers should verify actual usage patterns.
