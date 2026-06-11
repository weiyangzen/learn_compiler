# Research: sources/bpf-next/drivers/gpu/drm/atmel-hlcdc/Makefile

Source group: `group-001613-80a06ad0f601`
Grouped report: `Docs/researches/groups/group-001613-80a06ad0f601_research.md`

## `sources/bpf-next/drivers/gpu/drm/atmel-hlcdc/Makefile`
- Purpose: build recipe for the Atmel HLCDC DRM driver.
- Important symbols/configuration: composite object `atmel-hlcdc-dc-y` includes `crtc`, `dc`, `output`, and `plane` objects; exported under `obj-$(CONFIG_DRM_ATMEL_HLCDC)`.
- Dependencies: matches the Kconfig symbol above.
- Integration role: defines the translation-unit split: core device/driver logic, CRTC control, output/bridge attachment, and plane/layer handling.
- Risks: none in logic; useful mainly to understand which source files form the driver binary.
- Study notes: there are no optional sub-objects here, so all HLCDC functionality in this subset is always compiled together when enabled.
