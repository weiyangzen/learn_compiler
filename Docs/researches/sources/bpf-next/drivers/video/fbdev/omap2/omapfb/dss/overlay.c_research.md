# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/overlay.c

Source group: `group-003493-1bac1f0559f2`
Grouped report: `Docs/researches/groups/group-003493-1bac1f0559f2_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/overlay.c`
- Purpose: overlay object initialization/teardown plus overlay validity helpers.
- Important symbols: global `overlays`, `dss_init_overlays()`, `omap_dss_get_overlay()`, `dss_ovl_simple_check()`, `dss_ovl_check()`, `dss_ovl_use_replication()`.
- Dependencies: DSS feature queries, sysfs helper `dss_overlay_kobj_init()`, manager timing data.
- Integration role: provides the overlay inventory used by framebuffer and manager code; validation helpers are reused before hardware apply.
- Risks: overlay identity/name setup is positional like managers; simple checks rely on caller-provided `omap_overlay_info` consistency and only partially validate scaling/placement.
- Study notes: `dss_ovl_check()` uses manager resolution to ensure the positioned output rectangle fits the display area; replication decision is tied to RGB12U/RGB16 plus port width > 16.
