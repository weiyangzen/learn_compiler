# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_venc.h

Source group: `group-001708-087b062aec4f`
Grouped report: `Docs/researches/groups/group-001708-087b062aec4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_venc.h`
Purpose: public VENC interface for the Meson DRM driver. Important symbols: mode tags (`MESON_VENC_MODE_*`), `struct meson_cvbs_enci_mode`, exported PAL/NTSC presets, and APIs for HDMI mode validation/programming, CVBS setup, MIPI-DSI setup, field readback, vsync control, and init. Dependencies/integration: shared by encoder/display pipeline code and by callers that need CVBS presets or HDMI capability checks. Risks/study notes: this header is thin, but it defines the ABI between higher-level Meson display code and the low-level register sequencers in `meson_venc.c`.
