# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/irq_global.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/irq_global.h`
Global IRQ configuration header that marks IRQ versioning, conditionally imports generated receiver IRQ types, and defines software IRQ channel mapping from GP-device bit IDs. It is a small but central naming bridge; risk comes from dependence on external generated enums and the `HAS_NO_RX` compile-time switch.
