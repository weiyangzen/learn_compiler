# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi4_core.h

Source group: `group-003493-1bac1f0559f2`
Grouped report: `Docs/researches/groups/group-003493-1bac1f0559f2_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi4_core.h`
- Purpose: register map and public API for the OMAP4 HDMI core block.
- Important symbols: system/DDC/AV register offsets, field-value enums (`hdmi_core_inputbus_width`, `hdmi_core_dither_trunc`, `hdmi_core_packet_mode`, audio I2S flags), and config structs `hdmi_core_video_config` and `hdmi_core_packet_enable_repeat`.
- Dependencies: includes `hdmi.h`, so it relies on shared HDMI core/wrapper types such as `struct hdmi_core_data`, `struct hdmi_wp_data`, `struct hdmi_config`, `struct omap_dss_audio`.
- Integration role: ABI between `hdmi4_core.c` and the rest of the DSS HDMI stack; also centralizes register constants used by debug dump code.
- Risks: constants are raw offsets/bit encodings with no compile-time validation; typo-like names such as `HDMI_DEEPCOLORPACKECT*` and `op_dither_truc` can propagate confusion.
- Study notes: compare with `hdmi5_core.h` to see the IP generation shift from simpler OMAP4 AV/system blocks to a larger Synopsys-style HDMI core register layout.
