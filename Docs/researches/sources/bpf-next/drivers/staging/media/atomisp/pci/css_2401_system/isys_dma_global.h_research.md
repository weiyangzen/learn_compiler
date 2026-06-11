# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/isys_dma_global.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/isys_dma_global.h`
**Purpose:** global types/constants for the input-system DMA block. **Key symbols:** connection/extension enums, `isys2401_dma_port_cfg_t`, `isys2401_dma_cfg_t`, and `N_ISYS2401_DMA_CHANNEL_PROCS`. **Deps/integration:** used by DMA programming code to describe transfer shape and endpoint selection. **Risks/study notes:** comments explicitly call this a duplicated temporary definition pending a reusable device library, so architectural debt is acknowledged in-source.
