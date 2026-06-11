# Research: sources/bpf-next/drivers/video/fbdev/vfb.c

Source group: `group-003504-be84511ceb70`
Grouped report: `Docs/researches/groups/group-003504-be84511ceb70_research.md`

## `sources/bpf-next/drivers/video/fbdev/vfb.c`
- Purpose: Pure software virtual framebuffer backed by vmalloc’d RAM, mainly for testing or headless/demo use.
- Important symbols/configuration: `videomemorysize`, `mode_option`, and `vfb_enable` are module/boot controls; `vfb_check_var()` enforces geometry/bpp/memory limits; `vfb_set_par()` derives `fix.visual` and `line_length`; `vfb_mmap()` exposes the vmalloc buffer to userspace.
- Dependencies: fbdev core helpers like `fb_find_mode`, vmalloc/remap helpers, platform device self-registration.
- Integration role: Minimal fbdev implementation with no hardware IO, useful as a reference driver for fbdev semantics such as colormap handling, panning, and mmap.
- Risks: Single global `videomemory` assumes one device instance; `fix.smem_start` is a kernel virtual address rather than physical memory and is only meaningful in this driver’s mmap path; enablement is opt-in and easy to miss for built-in kernels.
- Study notes: `framebuffer_alloc(sizeof(u32) * 256, ...)` plus `info->pseudo_palette = info->par; info->par = NULL;` is intentional and worth noticing. The central flow is `vfb_probe()` -> `fb_find_mode()` -> `register_framebuffer()`.
