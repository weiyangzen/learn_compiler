# Research: sources/bpf-next/drivers/video/fbdev/sbuslib.c

Source group: `group-003497-aafdcad2e3ec`
Grouped report: `Docs/researches/groups/group-003497-aafdcad2e3ec_research.md`

## `sources/bpf-next/drivers/video/fbdev/sbuslib.c`
- Purpose: shared helper library for SBUS framebuffer drivers on sparc, encapsulating common `fb_var_screeninfo` filling, mmap translation tables, SPARC-specific colormap ioctls, and compat ioctl shims.
- Important logic: `sbusfb_fill_var()` pulls width/height defaults from OF properties; `sbusfb_mmap_helper()` interprets `struct sbus_mmap_map` descriptors and remaps IOSPACE PFNs page-by-page; `sbusfb_ioctl_helper()` implements `FBIOGTYPE` and SPARC colormap get/set paths using generic `fb_set_cmap()` / `info->cmap`.
- Dependencies/integration/risk: depends on SPARC fbio ABI (`<asm/fbio.h>`), OF property helpers, `io_remap_pfn_range`, and optional compat handling. Risks are subtle ioctl struct field handling, page-wise map matching semantics that silently skip unmapped holes, and a likely typo in the `FBIOGTYPE` path storing `fb_size` into `fb_cmsize` after already writing `0` there.
