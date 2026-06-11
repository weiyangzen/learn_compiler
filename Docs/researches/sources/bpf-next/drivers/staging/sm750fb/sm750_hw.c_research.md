# Research: sources/bpf-next/drivers/staging/sm750fb/sm750_hw.c

Source group: `group-003351-88a151c3b4ec`
Grouped report: `Docs/researches/groups/group-003351-88a151c3b4ec_research.md`

## `sources/bpf-next/drivers/staging/sm750fb/sm750_hw.c`
- Purpose: low-level hardware management for mapping resources, initializing clocks/outputs, programming timing registers, blanking, panning, and accel reset/wait.
- Important symbols/configuration: global `mmio750`; resource mapping `hw_sm750_map`; chip init `hw_sm750_inithw`; output routing `hw_sm750_output_set_mode`; mode validation/programming `hw_sm750_crtc_check_mode`, `hw_sm750_crtc_set_mode`; palette programming, blanking, accel init, DE wait loops, display panning.
- Dependencies: Linux PCI/MMIO APIs, `ddk750.h` helpers (`ddk750_init_hw`, `ddk750_get_vm_size`, `ddk750_set_mode_timing`, `ddk750_set_logical_disp_out`), software I2C helpers, register macros from `ddk750_reg.h`/`sm750_accel.h`.
- Integration role: this is the hardware backend behind the fbdev policy layer in `sm750.c`.
- Risks: `hw_sm750_crtc_set_mode()` appears to swap sync polarities by assigning vertical from `FB_SYNC_HOR_HIGH_ACT` and horizontal from `FB_SYNC_VERT_HIGH_ACT`; panel/CRT display control pixel-format programming uses OR without clearing previous format bits; `hw_sm750_pan_display()` ORs the new framebuffer address into the existing register instead of replacing address bits; `hw_sm750_map()` hardcodes MMIO size to `SZ_2M`; SM750LE DVI init is board-specific and assumes CH7301 presence via one register probe.
- Study notes: the most important runtime split is SM750LE versus non-LE; that affects blanking, DE wait registers, output enable, and DVI/I2C setup.
