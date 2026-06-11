# Research: sources/bpf-next/drivers/video/fbdev/carminefb.c

Source group: `group-003481-6126cdebb91e`
Grouped report: `Docs/researches/groups/group-003481-6126cdebb91e_research.md`

## `sources/bpf-next/drivers/video/fbdev/carminefb.c`
- PCI fbdev driver for the Fujitsu Carmine GPU, supporting up to two displays with fixed 32-bit truecolor framebuffers and a tiny built-in mode database (`640x480`, `800x600`).
- Important symbols/config: module params `fb_mode`, `fb_mode_str`, `fb_displays`; hardware wrappers `c_set_disp_reg()` / `c_set_hw_reg()`; mode validation `carmine_check_var()`; display programming `carmine_init_display_param()` and `set_display_parameters()`; global hardware bring-up `init_hardware()`; per-display allocation in `alloc_carmine_fb()`. It depends on `carminefb.h`, `carminefb_regs.h`, PCI BAR mapping, and fbdev core.
- Risks/study notes: mode support is hard-coded and per-driver, not EDID/firmware driven; DRAM init values are compile-time board assumptions; the mutable global `carminefb_fix` is reused across probe/remove; there is no PM support and no per-display mode independence beyond the shared module parameter.
