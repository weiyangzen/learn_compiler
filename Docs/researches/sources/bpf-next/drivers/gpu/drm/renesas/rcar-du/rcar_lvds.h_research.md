# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_lvds.h

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_lvds.h`
- Purpose: public API for DU code to control LVDS extended PLLs and query link topology.
- Important symbols: `rcar_lvds_pclk_enable()`, `rcar_lvds_pclk_disable()`, `rcar_lvds_dual_link()`, `rcar_lvds_is_connected()`.
- Dependencies/configuration: active only when `CONFIG_DRM_RCAR_LVDS` is enabled; otherwise returns `-ENOSYS` or `false`.
- Integration role: lets the DU driver treat LVDS mostly as a bridge, but still call special clock-control hooks for SoCs where LVDS generates DU clocks.
- Risks: callers must understand that `pclk_disable()` can also keep the encoder enabled in some extended-PLL cases; the stub API makes absence of support explicit.
- Study notes: this header is intentionally narrow; topology queries are as important as clock hooks.
