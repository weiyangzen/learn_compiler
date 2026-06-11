# Research: sources/bpf-next/drivers/media/platform/broadcom/bcm2835-unicam-regs.h

Source group: `group-002182-97a4394f1639`
Grouped report: `Docs/researches/groups/group-002182-97a4394f1639_research.md`

## `sources/bpf-next/drivers/media/platform/broadcom/bcm2835-unicam-regs.h`
- Purpose: register-offset and bitfield header for the Broadcom VC4/Unicam receiver block.
- Important symbols: control/status registers (`UNICAM_CTRL`, `UNICAM_STA`, `UNICAM_ICTL`, DMA address/stride registers), packing/unpacking fields in `UNICAM_IPIPE`, packet compare fields, lane control bits, and interrupt masks.
- Integration role: shared ABI contract for the Unicam driver’s MMIO programming, especially RX bring-up, interrupt decoding, and DMA buffer scheduling.
- Study note: the presence of both image-buffer and embedded-data buffer register sets directly matches the dual-node design in `bcm2835-unicam.c`.
