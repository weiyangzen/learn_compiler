# Research: sources/bpf-next/drivers/gpu/drm/rockchip/rk3066_hdmi.c

Source group: `group-001801-411ae6d1e3c1`
Grouped report: `Docs/researches/groups/group-001801-411ae6d1e3c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/rk3066_hdmi.c`
- Purpose: full Rockchip RK3066 HDMI controller driver, including MMIO register programming, bridge implementation, custom DDC/I2C adapter, power-state sequencing, infoframe writes, PHY tuning, and IRQ/HPD handling.
- Important symbols: `struct rk3066_hdmi`, `struct rk3066_hdmi_i2c`, `rk3066_hdmi_set_power_mode()`, `rk3066_hdmi_setup()`, bridge funcs for detect/EDID/infoframes, IRQ handlers, `rk3066_hdmi_i2c_xfer()`, `rk3066_hdmi_register()`, component bind/unbind.
- Integration role: unlike the newer wrappers, this file directly implements the HDMI bridge/controller logic rather than delegating to a shared Synopsys/Inno core.
- Dependencies: DRM bridge/EDID/HDMI infoframe helpers, syscon/regmap, clk, MMIO, Linux I2C adapter APIs, Rockchip encoder helpers, register definitions from `rk3066_hdmi.h`.
- Notable behavior: power mode transitions are staged through hardware states A/B/D/E; DDC is implemented through a controller-specific interrupt-driven FIFO mechanism; video timing and PHY programming are written directly through bespoke registers.
- Risks: many “magic” PHY register writes are undocumented in comments and come from semi-public knowledge. DDC/I2C flow assumes only EDID-style transactions. Bridge HDMI VSI support is stubbed out. Error paths around power-state changes and IRQ-driven EDID reads are hardware-sensitive.
- Study notes: this is the most self-contained hardware driver in the set and the best place to study the old-style non-shared Rockchip HDMI implementation.
