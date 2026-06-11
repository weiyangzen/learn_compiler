# Research: sources/bpf-next/drivers/media/pci/saa7134/saa7134-reg.h

Source group: `group-002172-c2650d4de884`
Grouped report: `Docs/researches/groups/group-002172-c2650d4de884_research.md`

## `sources/bpf-next/drivers/media/pci/saa7134/saa7134-reg.h`
- Purpose: shared hardware register map and bit definitions for SAA7130/33/34/35 chips.
- Important symbols/config: PCI device IDs; DMA register families `SAA7134_RS_*`; `MAIN_CTRL`, `IRQ1/IRQ2/IRQ_REPORT`, decoder/scaler/audio/I2C/TS/GPIO register offsets, and many bit masks used across the driver family.
- Dependencies: included by every implementation file here; macros encode both 32-bit register indices (`>> 2`) and raw 8-bit offsets depending on access pattern.
- Integration role: this header is the hardware ABI for the driver; channel numbering and interrupt meanings here explain why RA2 is TS, RA3 is audio DMA, and task A/B registers are shared across video/VBI setup.
- Risks: mixing byte-address and dword-index macros is easy to misuse; typo-preserved legacy names like `SAA7134_THRESHOULD` are part of the existing interface and should not be “cleaned up” casually.
- Study notes: when tracing code, first identify whether a call uses `saa_writeb/readb` or `saa_writel/readl`; that tells you whether the macro should already be shifted.
