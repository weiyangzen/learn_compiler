# Research: sources/bpf-next/drivers/gpu/drm/armada/armada_hw.h

Source group: `group-001612-df435c8e9adc`
Grouped report: `Docs/researches/groups/group-001612-df435c8e9adc_research.md`

## `sources/bpf-next/drivers/gpu/drm/armada/armada_hw.h`
- Purpose: MMIO register map and bitfield definitions for the Armada LCD/SPU display block; this is the hardware contract used by Armada plane/CRTC code.
- Important symbols: register offsets like `LCD_SPU_DMA_CTRL0`, `LCD_SPU_DMA_CTRL1`, `LCD_SPU_SRAM_PARA1`, timing registers, IRQ registers, and format/control encodings such as `CFG_DMA_FMT(x)`, `CFG_GRA_FMT(x)`, `CFG_CKMODE(x)`, `CFG_CSC_*`, `CKMODE_*`.
- Dependencies/integration: consumed by `armada_plane.c` and `armada_overlay.c` when building queued register writes; relies on generic kernel `BIT()` macro for some fields.
- Risks/study notes: many names are reused across unrelated registers (`CFG_*` is very overloaded), so call sites must pair masks with the correct register. Comment explicitly notes some registers are written from IRQ context, so concurrent register programming rules matter.
