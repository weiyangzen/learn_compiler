# Research: sources/bpf-next/drivers/media/platform/microchip/microchip-isc-regs.h

Source group: `group-002191-cf99e61c89bf`
Grouped report: `Docs/researches/groups/group-002191-cf99e61c89bf_research.md`

## `sources/bpf-next/drivers/media/platform/microchip/microchip-isc-regs.h`
Central register/bitfield definition header for ISC/XISC hardware. It maps control, front-end, clock, interrupt, DPC, white-balance, CFA, color-correction, gamma, scaler, CSC/CBC, subsampling, RLP, histogram, DMA, and version registers, plus SoC-specific block offsets like `ISC_SAMA7G5_CSC_OFFSET`. Integration role: every Microchip ISC source in this subset uses these symbolic offsets and masks instead of raw numbers; the offset model is what lets one common core support multiple hardware layouts. Study note: this file is the hardware contract and also reveals architectural differences, e.g. separate offsets for CSC/CBC/SUB/RLP/HIS/DMA between SAMA5D2 and SAMA7G5. Risk: several macros are similarly named (`PFE` vs `PFG`) and the clock selector mask expression `GENMASK(((n) * 17 + 8), ...)` is unusual enough to re-check against hardware docs if debugging clock parent selection.
