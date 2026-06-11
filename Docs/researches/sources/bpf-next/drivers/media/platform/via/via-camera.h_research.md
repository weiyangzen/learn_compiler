# Research: sources/bpf-next/drivers/media/platform/via/via-camera.h

Source group: `group-002227-230147aa7b5c`
Grouped report: `Docs/researches/groups/group-002227-230147aa7b5c_research.md`

## `sources/bpf-next/drivers/media/platform/via/via-camera.h`
- Purpose: pure register/bitfield header for a VIA capture engine; no logic, just MMIO offsets and masks for interrupt control, capture interface setup, scaling, VBI/video buffers, strides, TS error counters.
- Important symbols: `VCR_INTCTRL`, `VCR_TSC`, `VCR_CAPINTC`, `VCR_VBUF{1,2,3}`, `VCR_VSTRIDE`; comments document field semantics, including input bus mode selection, byte ordering, deinterlace mode, filter selection, FIFO thresholds, and the “second capture engine = +0x1000” rule.
- Integration/risk/study notes: consumers must compose masks correctly and shift stride fields (`VCR_VS_STRIDE_SHIFT`); several comments show uncertainty or hardware quirks (`WTF "bit stream selection"`, non-functional DMA method), so any caller should treat some fields as poorly specified hardware ABI.
