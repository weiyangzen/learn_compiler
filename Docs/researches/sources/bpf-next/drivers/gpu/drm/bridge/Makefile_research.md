# Research: sources/bpf-next/drivers/gpu/drm/bridge/Makefile

Source group: `group-001613-80a06ad0f601`
Grouped report: `Docs/researches/groups/group-001613-80a06ad0f601_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/Makefile`
- Purpose: build map for generic bridge drivers and subdirectories.
- Important symbols/configuration: one-line `obj-$(CONFIG_...)` mappings for each bridge; `tda998x-y` composite; subdirectory inclusion for `analogix/`, `cadence/`, `imx/`, and `synopsys/`.
- Dependencies: Kconfig symbols from the bridge menu.
- Integration role: ties the bridge menu to actual object composition and reveals which drivers are single TU versus multi-file.
- Risks: none in runtime logic; useful for understanding compilation boundaries.
- Study notes: `adv7511/` is built as a subdirectory object when `CONFIG_DRM_I2C_ADV7511` is enabled.
