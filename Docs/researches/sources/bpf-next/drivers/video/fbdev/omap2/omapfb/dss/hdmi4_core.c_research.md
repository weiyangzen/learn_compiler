# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi4_core.c

Source group: `group-003493-1bac1f0559f2`
Grouped report: `Docs/researches/groups/group-003493-1bac1f0559f2_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi4_core.c`
- Purpose: OMAP4/TI81xx HDMI core implementation for EDID/DDC, video core programming, AVI/audio infoframes, audio clocking, and core resource init.
- Important symbols: `hdmi4_read_edid()`, `hdmi4_configure()`, `hdmi4_audio_config()`, `hdmi4_audio_start()/stop()`, and internal helpers like `hdmi_core_ddc_init()`, `hdmi_core_video_config()`, `hdmi_core_audio_config()`.
- Dependencies: heavy use of register helpers/macros from `hdmi.h`/`dss.h` (`REG_FLD_MOD`, `REG_GET`, `hdmi_read_reg`, `hdmi_wait_for_bit_change`), WP-side setup via `hdmi_wp_*`, feature gating via `dss_has_feature()`, and ALSA IEC/CEA structs.
- Integration role: sits between the higher-level OMAP HDMI driver and the raw HDMI core registers; WP config sets transport/timing while this file programs core AV/system/DDC state.
- Risks: EDID path only reads base block plus at most one extension; checksum uses `char` accumulator; audio config mutates caller-owned `audio->cea->db1_ct_cc`; channel mapping is hardcoded; many register sequences assume polling succeeds and return generic `-EIO`/`-ETIMEDOUT`.
- Study notes: note the separation of wrapper vs core responsibilities, the 24-bit-only video packet mode path, and OMAP4-specific audio handling differences such as `CTS` SW/HW mode selection and MCLK feature checks.
