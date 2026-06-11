# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi4_core.h

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi4_core.h`
OMAP4 HDMI core register map and public API surface for core/DDC/audio control. Key content is MMIO offsets for system/DDC/AV blocks, enums for bus width, dithering, deep color, packet mode, and I2S flags, plus `hdmi_core_video_config` and packet-repeat control structs. Depends on `hdmi.h` types like `hdmi_core_data`, `hdmi_wp_data`, `hdmi_config`, `omap_dss_audio`; integration role is to define the ABI between generic HDMI driver code and OMAP4 core implementation. Risk/study note: it is mostly raw register/constants glue, so correctness depends on exact bit/offset usage elsewhere; some names/values are duplicated aliases for different semantic fields.
