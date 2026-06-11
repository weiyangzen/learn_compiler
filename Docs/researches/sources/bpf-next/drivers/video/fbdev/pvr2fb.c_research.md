# Research: sources/bpf-next/drivers/video/fbdev/pvr2fb.c

Source group: `group-003495-ba828025cfd1`
Grouped report: `Docs/researches/groups/group-003495-ba828025cfd1_research.md`

## `sources/bpf-next/drivers/video/fbdev/pvr2fb.c`
- Purpose: Dreamcast/PCI PowerVR2 framebuffer driver with mode programming via direct MMIO, optional DMA-backed writes, and board-specific init for Dreamcast vs PCI cards.
- Important symbols/config:
  - Global `currentpar` tracks live timing/register state; `fb_info` is also global.
  - `pvr2_modedb[]` is tiny: NTSC interlaced, a broken NTSC 240-line mode, and VGA 640x480.
  - `pvr2fb_set_par()` derives hardware border/display-window values from fb timings and cable/output mode.
  - `pvr2_init_display()` writes the actual display registers; `pvr2_update_display()` updates scanout start addresses for panning.
  - Optional features: `CONFIG_PVR2_DMA`, `CONFIG_SH_STORE_QUEUES`, `CONFIG_SH_DREAMCAST`, `CONFIG_PCI`.
- Dependencies/integration:
  - Uses Dreamcast-specific registers (`PCTRA`, `PDTRA`, `VOUTC`) and optionally SH DMA/store queues.
  - Board dispatch is via `board_driver[]`, calling either Dreamcast init or PCI probe/driver registration.
  - Exposes standard fbdev ops; deferred mode/pan/blank changes are applied in the vertical blank IRQ handler.
- Risks:
  - Heavily global design (`currentpar`, `fb_info`, deferred state flags) limits reentrancy and multi-device safety.
  - `pvr2fb_set_par()` computes `disp_start` as `smem_start + (line_length * yoffset) * line_length`; this arithmetic is unusual and worth scrutiny because it multiplies by `line_length` twice.
  - Comments explicitly say some timing constants and modes are under-researched/broken.
  - Deferred state (`do_vmode_full`, `do_vmode_pan`, `do_blank`) is shared mutable state touched by IRQ and normal paths.
- Study notes:
  - The large file comment explains the pseudo-margin conversion model; that is the conceptual center.
  - Compare `pvr2fb_check_var()` and `pvr2fb_set_par()` to see how fb timings map back to Dreamcast registers.
  - For platform split, read `pvr2fb_common_init()`, then Dreamcast init, then PCI probe.
