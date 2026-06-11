# Research: sources/bpf-next/drivers/media/pci/tw5864/tw5864-reg.h

Source group: `group-002176-c2606fb14a47`
Grouped report: `Docs/researches/groups/group-002176-c2606fb14a47_research.md`

## `sources/bpf-next/drivers/media/pci/tw5864/tw5864-reg.h`
- Purpose: register and bitfield map for TW5864 direct, indirect, PCI-master, audio, video, DDR, and interrupt spaces.
- Important symbols/config: large sets of `TW5864_*` offsets/bit masks, including encoder control (`TW5864_DSP*`, `TW5864_VLC*`), interrupts (`TW5864_INTR_*`, `TW5864_PCI_INTR_*`), indirect decoder/audio registers, and DMA/DDR control.
- Dependencies: used by all TW5864 source files through `tw5864.h`.
- Integration role: the hardware contract for MMIO access; comments encode substantial behavioral knowledge missing from formal APIs.
- Risks: several comments explicitly mark registers/bit meanings as undeclared/guessed; consumers must treat some definitions as reverse-engineered rather than authoritative.
- Study notes: this file is essential for understanding the driver. The visible code uses only a subset, but the comments document frame formats, interrupt routing, indirect register access, and audio/video channel layout.
