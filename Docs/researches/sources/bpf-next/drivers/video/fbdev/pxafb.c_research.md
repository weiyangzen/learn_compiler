# Research: sources/bpf-next/drivers/video/fbdev/pxafb.c

Source group: `group-003495-ba828025cfd1`
Grouped report: `Docs/researches/groups/group-003495-ba828025cfd1_research.md`

## `sources/bpf-next/drivers/video/fbdev/pxafb.c`
- Purpose: Main framebuffer driver for PXA2xx/PXA3xx LCD controllers, including base scanout, optional smart-panel refresh, optional overlays, cpufreq handling, DT/platform-data mode setup, and power sequencing.
- Important symbols/config:
  - `pxafb_info` is the central object; shadow register fields `reg_lccr*` hold programmed state.
  - Format/timing pipeline: `pxafb_check_var()` -> `pxafb_set_par()` -> `pxafb_activate_var()`.
  - DMA setup is descriptor-driven via `setup_frame_dma()` and `setup_base_frame()`.
  - Controller state machine: `C_*` enums, `pxafb_schedule_work()`, `set_ctrlr_state()`, worker `pxafb_task()`.
  - Optional subsystems:
    - `CONFIG_FB_PXA_OVERLAY`: overlay framebuffers and branch descriptors.
    - `CONFIG_FB_PXA_SMARTPANEL`: smart-panel command queue and refresh thread.
    - `CONFIG_CPU_FREQ`: disable/reenable around LCD clock changes.
    - `CONFIG_FB_PXA_PARAMETERS`: command-line overrides.
- Dependencies/integration:
  - Depends on `pxafb.h`, `pxa3xx-regs.h`, platform data `video-pxafb.h`, optional DT graph/display timing parsing, regulator, clock, DMA coherent descriptor memory, and allocated framebuffer RAM.
  - Registers as platform driver `"pxa2xx-fb"` with OF matches for PXA270/PXA300/PXA2xx LCDC.
  - Integrates with fbdev core, cpufreq notifiers, PM ops, and optional backlight/LCD platform callbacks.
- Risks:
  - Very stateful driver: shadow registers, async worker, IRQ completions, smart-panel thread, cpufreq transitions, and overlays all interact.
  - Timing and pixel-format encoding are spread across helper layers (`pxafb_var_to_bpp`, `pxafb_var_to_lccr3`, `pxafb_set_pixfmt`); mistakes here propagate into both controller and palette setup.
  - Overlay support uses `var.nonstd` as an encoded transport for xpos/ypos/format, which is opaque and easy to misuse.
  - Memory ownership is mixed: DMA descriptors via coherent DMA, primary framebuffer via `alloc_pages_exact`, overlays via separate allocations.
- Study notes:
  - Start with `pxafb_probe()` and `pxafb_init_fbinfo()` for object construction.
  - Then follow base path: `check_var` -> `set_par` -> `activate_var` -> `set_ctrlr_state`.
  - Only after that read overlay and smart-panel blocks; they are substantial side subsystems.
