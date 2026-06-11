# Research: sources/bpf-next/drivers/gpu/drm/rockchip/rk3066_hdmi.h

Source group: `group-001801-411ae6d1e3c1`
Grouped report: `Docs/researches/groups/group-001801-411ae6d1e3c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/rockchip/rk3066_hdmi.h`
- Purpose: register map, bit definitions, audio constants, and protocol values for the RK3066 HDMI controller.
- Important symbols: GRF selector (`GRF_SOC_CON0`, `HDMI_VIDEO_SEL`), DDC addresses/rates, all HDMI register offsets, and enumerated bit masks for power modes, audio input config, video formats, interrupts, and hotplug sense.
- Integration role: defines the entire MMIO ABI consumed by `rk3066_hdmi.c`, including controller power-state sequencing and DDC/EDID handling.
- Dependencies: standard `BIT()` usage via included kernel headers from C files.
- Risks: dense numeric definitions with mixed register/bit semantics make misuse easy; any wrong mask directly misprograms hardware.
- Study notes: the enum block is effectively the controller programming manual distilled into C macros.
