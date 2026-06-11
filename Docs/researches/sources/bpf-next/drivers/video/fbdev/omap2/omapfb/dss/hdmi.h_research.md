# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi.h

Source group: `group-003492-30035d011354`
Grouped report: `Docs/researches/groups/group-003492-30035d011354_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi.h`
- Purpose: shared HDMI internal header for OMAP4-era HDMI wrapper/PLL/PHY/core and audio integration.
- It defines wrapper, PLL, and PHY register offsets plus IRQ flag constants, along with helper macros `REG_FLD_MOD` and `REG_GET` built on DSS bitfield helpers.
- Important enums model hardware command values and configuration choices: HDMI PLL/PHY power states, HDMI vs DVI mode, packing/audio layout/sample/CTS/MCLK options.
- Core data structures: `hdmi_config`, `hdmi_wp_data`, `hdmi_pll_data`, `hdmi_phy_data`, `hdmi_core_data`, and the top-level `struct omap_hdmi` that aggregates locks, runtime state, regulator, output device, audio state, and sub-block handles.
- The header also declares the cross-file function surface for wrapper/PLL/PHY/common/audio helpers and EDID/audio-related configuration.
- Risks: register programming here is raw and bitfield-heavy; structure layout changes affect `hdmi4.c` and other HDMI support files directly.
