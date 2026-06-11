# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/omapfb-ioctl.c

Source group: `group-003493-1bac1f0559f2`
Grouped report: `Docs/researches/groups/group-003493-1bac1f0559f2_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/omapfb-ioctl.c`
- Purpose: legacy `omapfb` ioctl implementation spanning plane setup/query, memory allocation/query, update mode, color keying, VSYNC/GO waits, TE, memory readback, and display info.
- Important symbols: `omapfb_ioctl()`, `omapfb_setup_plane()`, `omapfb_setup_mem()`, `omapfb_set/get_update_mode()`, `_omapfb_set_color_key()`, `omapfb_memory_read()`.
- Dependencies: framebuffer core, user-copy APIs, DSS overlay/manager/display ops, omapfb internal region locking/allocation helpers, VRFB/OMAPFB UAPI headers.
- Integration role: user-space control plane for old OMAP framebuffer clients, bridging ioctls into overlay manager/display operations.
- Risks: some paths rely on legacy parsing/helpers (`simple_strtoul`, shallow struct copies, static global `omapfb_color_keys[2]`); plane setup temporarily swaps framebuffer region and must unwind carefully on failure; many ioctls assume a display driver callback exists.
- Study notes: memory management distinguishes primary region vs alternate region through encoded `mem_idx`; `FBIO_WAITFORVSYNC` is accepted only for `crt == 0` and then mapped to manager `wait_for_vsync()`.
