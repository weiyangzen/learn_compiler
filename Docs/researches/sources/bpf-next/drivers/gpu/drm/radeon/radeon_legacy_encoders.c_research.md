# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_legacy_encoders.c

Source group: `group-001790-a3a92a7bc2b6`
Grouped report: `Docs/researches/groups/group-001790-a3a92a7bc2b6_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_legacy_encoders.c`
- Purpose: legacy encoder implementations for LVDS, internal/external TMDS, primary DAC, TV DAC, backlight support, mode detection, and encoder object creation.
- Important symbols/configuration: each encoder class has DRM helper callbacks for `dpms/prepare/mode_set/commit/detect/disable`; `radeon_legacy_backlight_init` registers a native backlight device and infers polarity heuristically; `radeon_add_legacy_encoder` maps BIOS/ATOM encoder IDs to concrete DRM encoders and private data.
- Dependencies/integration/risk notes: depends on `radeon_mode.h` structures, BIOS-specific data sources (AtomBIOS vs ComBIOS), backlight, ACPI video policy, and external TMDS/I2C helpers. Detection paths are invasive register pokes with delays and hardware-generated load sensing; several OEM/mac/ASIC quirks are hard-coded, so this is a high-regression area when touching register sequencing.
