# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/dma_global.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/dma_global.h`
Higher-level DMA API surface over v2 defs: connection/extension enums, command packing macros, command classification bits, helper send/config macros, and channel-config structs. It ties `hive_isp_css_defs.h` connection IDs to DMA hardware and is heavily macro-driven; the main risks are side-effect-prone multi-statement macros and the narrow `u8` fields in config structs despite wider hardware parameter fields.
