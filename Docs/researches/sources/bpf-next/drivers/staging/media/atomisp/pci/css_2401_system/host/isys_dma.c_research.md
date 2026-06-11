# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/host/isys_dma.c

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/host/isys_dma.c`
**Purpose:** minimal host-side DMA helper implementation for the input system. **Key symbols:** `N_ISYS2401_DMA_CHANNEL_PROCS`, `isys2401_dma_set_max_burst_size()`. **Deps/integration:** uses private register-store helper plus DMA register macros to tune burst size. **Risks/study notes:** only burst-size programming is present here; assertions enforce 1..255, so invalid caller input is treated as programmer error.
