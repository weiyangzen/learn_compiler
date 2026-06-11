# Research: sources/bpf-next/drivers/media/pci/tw686x/tw686x-regs.h

Source group: `group-002177-e2e5f35a6eac`
Grouped report: `Docs/researches/groups/group-002177-e2e5f35a6eac_research.md`

## `sources/bpf-next/drivers/media/pci/tw686x/tw686x-regs.h`
- Purpose: register map and bitfield definitions for TW686x DMA controller and video decoder blocks.
- Important symbols/config: array-generating macros `REG8_1/2/8`, `VDREG8`, `VDREG2`; DMA register indices such as `DMA_CMD`, `DMA_CHANNEL_ENABLE`, `DMA_PAGE_TABLE{0,1}_ADDR`; decoder controls like `BRIGHT`, `CONTRAST`, `SDT`, `VIDEO_FIELD_CTRL`; mode constants `TW686X_{FIELD,FRAME,SG}_MODE`.
- Dependencies/integration: included by both the core and video paths; array constants are indexed by channel number, so the rest of the driver treats registers as per-channel tables.
- Risks: register numbers are raw magic from hardware; misuse of shared-vs-per-channel SG tables depends on chip generation logic elsewhere; `TW686X_FIFO_ERROR(x)` is broad (`x & ~0xff`) and intentionally treats upper status bits as fault indicators.
- Study notes: this header is the ABI contract between driver logic and silicon; understanding the per-channel arrays is necessary before following `tw686x-video.c`.
