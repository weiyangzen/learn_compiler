# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/Kconfig

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/Kconfig`
- Purpose: feature matrix for the Renesas R-Car DU driver and its internal encoders/compositor helpers.
- Important symbols/configuration: `DRM_RCAR_DU` main tristate; optional booleans controlling CMM/LVDS/MIPI-DSI support with matching hidden `def_tristate` symbols; `DRM_RCAR_VSP` and `DRM_RCAR_WRITEBACK` depend on SoC/architecture and external VSP1 support.
- Dependencies/integration: selects KMS/display/GEM DMA helper stacks and bridge/panel/reset subsystems as needed.
- Risks: split user-visible boolean vs hidden tristate pattern means build outputs depend on combined settings; some defaults are architecture-specific (`ARM64` writeback/VSP defaults).
- Study notes: these options map directly to the `Makefile` conditionals and to runtime checks for CMM/LVDS/DSI/VSP features.
