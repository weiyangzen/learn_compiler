# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_i2c.c

Source group: `group-001790-a3a92a7bc2b6`
Grouped report: `Docs/researches/groups/group-001790-a3a92a7bc2b6_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_i2c.c`
- Purpose: Radeon display-side I2C/DDC transport layer. It probes EDID (`radeon_ddc_probe`), exposes per-connector buses (`radeon_i2c_create/init/add/lookup`), implements GPIO bit-banging, and selects DDC/clock-data mux ports on routed boards.
- Important symbols/configuration: `pre_xfer`/`post_xfer` switch GPIO pads into software I2C mode; `r100_hw_i2c_xfer` and `r500_hw_i2c_xfer` drive ASIC-specific hardware engines; `radeon_hw_i2c_xfer` dispatches by `rdev->family`; adapter choice depends on `rec->mm_i2c`, `rec->hw_capable`, global `radeon_hw_i2c`, and `ASIC_IS_DCE3`.
- Dependencies/integration/risk notes: heavily tied to register macros (`RREG32/WREG32`), `radeon_i2c_bus_rec`, DRM EDID helpers, and Atom/ComBIOS init paths. Many families are explicitly unsupported or marked `/* todo */`; transfer loops are polling/timeout based; router programming writes fixed device registers (`0x1`, `0x3`), so misdescribed mux metadata can silently break detection.
