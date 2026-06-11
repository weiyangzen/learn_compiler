# Research: sources/bpf-next/drivers/video/fbdev/tcx.c

Source group: `group-003503-f5a93eada53f`
Grouped report: `Docs/researches/groups/group-003503-f5a93eada53f_research.md`

## `sources/bpf-next/drivers/video/fbdev/tcx.c`
- Purpose: SBUS framebuffer driver for Sun TCX, including Brooktree DAC programming, SBUS mmap/ioctl helpers, and control-plane reset handling.
- Important symbols/config: `struct tcx_par` holds DAC/THC/TEC/control-plane mappings, SBUS mmap table, and `lowdepth`; OF property `tcx-8-bit` selects 8-bit-only behavior; `TCX_THC_MISC_*` flags drive blanking.
- Dependencies: built around `sbuslib.h` helpers such as `FB_DEFAULT_SBUS_OPS`, `sbusfb_mmap_helper()`, and `sbusfb_ioctl_helper()`; resource indices are fixed by SBUS device layout.
- Integration role: `tcx_probe()` maps RAM/DAC/TEC/THC resources, populates an SBUS mmap table, initializes the Brooktree DAC, resets the control plane, allocates cmap, and registers the framebuffer.
- Risks: `__tcx_set_control_plane()` linearly rewrites the full control plane and is triggered from reset/pan paths; correctness depends on resource index mapping and on `lowdepth` disabling the right SBUS mmap windows.
- Study notes: `tcx_pan_display()` does not pan in hardware; it just re-applies control-plane reset semantics. `tcx_blank()` manipulates sync/video bits directly in `thc_misc`, which is the main power-management path visible here.
