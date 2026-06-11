# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_encoder_cvbs.c

Source group: `group-001707-b728f76b96be`
Grouped report: `Docs/researches/groups/group-001707-b728f76b96be_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_encoder_cvbs.c`
- Purpose: DRM bridge/encoder for composite video output, exposing fixed PAL/NTSC modes and programming the analog VDAC path.
- Key symbols/config: `struct meson_encoder_cvbs`, global `meson_cvbs_modes[]`, `meson_cvbs_get_mode()`, bridge funcs for mode validation/get_modes/atomic enable-disable, and probe/remove routines.
- Dependencies/integration: Calls `meson_venci_cvbs_mode_set()` and `meson_vclk_setup(...MESON_VCLK_TARGET_CVBS...)`; uses DT graph port 0 to find the downstream composite connector bridge, then creates a `drm_bridge_connector`.
- Risks/study notes: Mode support is intentionally hardcoded to two interlaced SD timings. Analog register programming differs by SoC (`GXBB`, `GXL/GXM`, `G12A`) with magic values and no abstraction. If the remote DT bridge is absent, probe silently returns success with no CVBS output.
