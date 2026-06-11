# Research: sources/bpf-next/drivers/media/usb/cx231xx/cx231xx-vbi.h

Source group: `group-002246-e1ea7a440301`
Grouped report: `Docs/researches/groups/group-002246-e1ea7a440301_research.md`

## `sources/bpf-next/drivers/media/usb/cx231xx/cx231xx-vbi.h`
- Purpose: VBI-specific public header for queue ops, capture geometry, URB sizing, and function prototypes.
- Important symbols: line ranges/constants (`NTSC_VBI_START_LINE`, `PAL_VBI_LINES`), raw VBI geometry (`VBI_STRIDE`, `VBI_SAMPLES_PER_LINE`), and transfer sizing (`CX231XX_NUM_VBI_PACKETS`, `CX231XX_NUM_VBI_BUFS`).
- Dependencies: declares functions against `struct cx231xx`, `struct cx231xx_dmaqueue`, and `struct urb` without including their defining headers; inclusion order therefore matters.
- Integration role: consumed by both `cx231xx-vbi.c` and `cx231xx-video.c` so the VBI device setup and runtime logic share the same constants.
- Risks: duplicates some geometry concepts that also exist in `cx231xx.h` (`VBI_LINE_LENGTH` vs `VBI_SAMPLES_PER_LINE`/`VBI_STRIDE`), which increases maintenance drift risk.
- Study notes: the line-count macros are field-local counts, not full-frame line counts.
