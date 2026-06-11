# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/omapfb-sysfs.c

Source group: `group-003494-0b98984e28c4`
Grouped report: `Docs/researches/groups/group-003494-0b98984e28c4_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/omapfb-sysfs.c`
- Purpose: exports per-framebuffer sysfs controls for rotation type, mirroring, overlay attachment, per-overlay rotation, backing store size, and display update mode.
- Important symbols/configuration: attributes in `omapfb_attrs[]`; mutators `store_rotate_type`, `store_mirror`, `store_overlays`, `store_overlays_rotate`, `store_size`, `store_upd_mode`.
- Dependencies: fbdev locking (`lock_fb_info`), OMAP fb core helpers (`check_fb_var`, `set_fb_fix`, `omapfb_apply_changes`, `omapfb_realloc_fbmem`), and display/update helpers.
- Integration role: this is the user-space control plane for runtime reconfiguration beyond standard fb ioctls, especially overlay routing and memory resizing.
- Risks: several stores mutate in-memory state before full validation or apply, and there is little rollback on failure; `store_overlays()` reparses comma-separated overlay ids with minimal syntax checking; `store_size()` requires overlays to be disabled and mmap count zero, so it is sensitive to concurrency and userspace mappings.
- Study notes: `get_overlay_fb()` is the ownership check preventing one overlay from backing multiple framebuffers; the file mixes fb lock, device mutex, and region rwsem patterns that matter for race analysis.
