# Research: sources/bpf-next/drivers/video/fbdev/omap/lcdc.c

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap/lcdc.c`
Purpose: OMAP1 internal LCD controller implementation, including palette handling, LCD DMA orchestration, controller IRQ handling, VRAM/palette allocation, update-mode transitions, and the `omap1_int_ctrl` controller vtable.

Important symbols/configuration: global `lcdc` struct tracks update mode, framebuffer geometry, color mode, palette buffer, IRQ completions, clock, DMA callback, and allocated VRAM; `setup_lcd_dma()` converts fbdev state into LCD DMA programming; `omap_lcdc_setup_plane()` validates plane/channel and derives palette/bpp mode; `load_palette()` performs a DMA palette load with IRQ completion; `setup_regs()` writes LCDC timing/control registers from `lcd_panel`; `omap_lcdc_set_update_mode()` enables auto-update scanout for internal mode; `omap_lcdc_init()` allocates clocks/IRQ/DMA/VRAM.

Dependencies/integration role: consumes `lcd_dma.c` APIs, `lcdc.h` register constants, `omapfb.h` panel/controller abstractions, and kernel DMA-coherent allocation. `omapfb_main.c` picks `omap1_int_ctrl` when controller name is `"internal"`.

Risks: singleton global state and many `BUG()`s on unsupported modes; only one plane supported; internal controller mode only handles auto-update, while external/manual flows are delegated elsewhere; palette and framebuffer are allocated from WC DMA memory, so alignment/size assumptions matter.

Study notes: this file is the bridge between generic fbdev mode setting and OMAP1 hardware; read `omap_lcdc_setup_plane()` and `setup_lcd_dma()` together to understand how color format and rotation affect DMA programming.
