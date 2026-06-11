# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi.h

Source group: `group-001756-cfb12d76b6bf`
Grouped report: `Docs/researches/groups/group-001756-cfb12d76b6bf_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi.h`
- Purpose: shared HDMI register definitions, enums, data structures, and helper prototypes covering wrapper, PLL, PHY, audio, and the top-level `struct omap_hdmi`.
- Important symbols: WP/PLL/PHY register offsets, IRQ bits (`HDMI_IRQ_*`), power enums (`hdmi_pll_pwr`, `hdmi_phy_pwr`), audio configuration structs, `struct hdmi_wp_data`, `struct hdmi_pll_data`, `struct hdmi_phy_data`, `struct hdmi_core_data`, `struct omap_hdmi`, and helper APIs like `hdmi_wp_*`, `hdmi_pll_*`, `hdmi_phy_*`.
- Dependencies: HDMI kernel headers, CEC, DRM bridge, audio glue, and shared DSS types from `dss.h`.
- Integration role: common interface for `hdmi4.c`, `hdmi4_core.c`, and CEC/audio helpers. It defines how the HDMI block is split into wrapper/core/PLL/PHY submodules.
- Risks: many fields in `struct omap_hdmi` are cross-cutting state guarded by different locks (`mutex` plus `audio_playing_lock`), so misuse can create ordering bugs. Register macros are raw offsets without typing.
- Study notes: pair this with `hdmi4.c` for lifecycle and `hdmi4_core.c` for programming details. The separation between WP, core, PLL, and PHY is central.
