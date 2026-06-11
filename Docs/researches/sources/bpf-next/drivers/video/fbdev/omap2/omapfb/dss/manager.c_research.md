# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/manager.c

Source group: `group-003493-1bac1f0559f2`
Grouped report: `Docs/researches/groups/group-003493-1bac1f0559f2_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/manager.c`
- Purpose: allocation/registration-time initialization and validation helpers for DSS overlay managers.
- Important symbols: global `managers`, `dss_init_overlay_managers()`, `omap_dss_get_overlay_manager()`, `dss_mgr_simple_check()`, `dss_mgr_check()`, and helper checks for z-order, timings, LCD config.
- Dependencies: DSS feature query functions, overlay validation via `dss_ovl_check()`, DISPC timing checks.
- Integration role: provides the manager objects referenced throughout output/overlay drivers and centralizes basic legality checks before manager apply.
- Risks: manager identity assignment is positional via `switch(i)` and assumes a bounded number/order of managers; sysfs init logs errors but does not fail setup.
- Study notes: `dss_mgr_check()` is a composite validator across manager, LCD port, and attached overlay state; free-z-order platforms enforce unique `zorder` across all manager overlays.
