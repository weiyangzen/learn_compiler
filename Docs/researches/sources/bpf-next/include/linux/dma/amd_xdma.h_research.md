# Research: sources/bpf-next/include/linux/dma/amd_xdma.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dma/amd_xdma.h`
Purpose: minimal API for AMD XDMA user interrupt management on platform devices.

Important symbols: `xdma_enable_user_irq()`, `xdma_disable_user_irq()`, and `xdma_get_user_irq()`. Dependencies are `platform_device` and interrupt types.

Integration role: platform-side consumers can enable, disable, or resolve user IRQ lines exposed by the XDMA core. Risk: the interface is intentionally sparse; caller expectations about IRQ numbering and lifetime must come from the implementation.

Study notes: this is a narrow integration header, not a controller model.
