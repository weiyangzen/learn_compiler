# Research: sources/bpf-next/include/uapi/linux/omapfb.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/omapfb.h`
Purpose: framebuffer/control ABI for OMAP display hardware. It defines an ioctl namespace (`OMAPFB_*` built on `OMAP_IO*`), capability and format flags, overlay/plane/memory structs (`omapfb_plane_info`, `omapfb_mem_info`, `omapfb_update_window`, etc.), and display/VRAM/tearsync query types. Risks/study: this mixes legacy framebuffer conventions with OMAP-specific overlay control, includes `size_t` and `void __user *` in `omapfb_memory_read`, and exposes many flag-based feature combinations that must match driver capabilities.
