# Research: sources/bpf-next/drivers/media/platform/st/stm32/dma2d/dma2d-hw.c

Source group: `group-002216-76e4cbfd1847`
Grouped report: `Docs/researches/groups/group-002216-76e4cbfd1847_research.md`

## `sources/bpf-next/drivers/media/platform/st/stm32/dma2d/dma2d-hw.c`
- Purpose: thin register-programming layer for STM32 DMA2D hardware.
- Important symbols: `dma2d_start`, `dma2d_get_int`, `dma2d_clear_int`, `dma2d_config_common`, `dma2d_config_out`, `dma2d_config_fg`, `dma2d_config_bg`. Helpers `reg_read/write/update_bits` centralize relaxed MMIO access.
- Dependencies: register offsets and bitfields from `dma2d-regs.h`; device/frame structures from `dma2d.h`.
- Integration role: called by `dma2d.c`’s mem2mem engine to program operation mode, source/destination addresses, pixel format conversion, alpha/color fields, and interrupt enables.
- Risks: bitfield programming is intentionally low-level; callers must supply consistent `frm->fmt->cmode`, `line_offset`, and alpha state. Some masks use caller-shifted values directly, so bad inputs can silently program wrong fields.
- Study notes: this file is mechanical; pair it with `device_run()` in `dma2d.c` to see the full transaction setup order.
