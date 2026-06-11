# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_mode.h

Source group: `group-001790-a3a92a7bc2b6`
Grouped report: `Docs/researches/groups/group-001790-a3a92a7bc2b6_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_mode.h`
- Purpose: central display/modesetting private header defining Radeon display data structures, enums, constants, and function prototypes spanning connectors, encoders, CRTCs, I2C, TV, DP, PLLs, backlight, and BIOS helpers.
- Important symbols/configuration: key structs include `radeon_i2c_bus_rec`, `radeon_i2c_chan`, `radeon_mode_info`, `radeon_crtc`, `radeon_encoder`, `radeon_connector`, and legacy encoder-private structs; enums cover RMX, TV standards, HPD pins, underscan, audio, dithering, connector tables; `RADEON_MAX_*` constants size arrays and IRQ/display resources.
- Dependencies/integration/risk notes: this file is the type-level map for the whole display stack and exposes many family/firmware crossovers (AtomBIOS, ComBIOS, DP AUX, TV, backlight, scanout). Changes here have high blast radius because function prototypes and structure layouts are shared broadly across DRM Radeon code.
