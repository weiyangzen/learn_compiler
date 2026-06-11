# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_vclk.h

Source group: `group-001707-b728f76b96be`
Grouped report: `Docs/researches/groups/group-001707-b728f76b96be_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_vclk.h`
- Purpose: Public interface for video clock validation/setup.
- Key symbols/config: VCLK targets (`CVBS`, `HDMI`, `DMT`), `MESON_VCLK_CVBS`, and declarations for `meson_vclk_dmt_supported_freq()`, `meson_vclk_vic_supported_freq()`, and `meson_vclk_setup()`.
- Dependencies/integration: Consumed by encoder drivers to validate modes and program clocks.
- Risks/study notes: The API passes multiple derived frequencies (`phy`, `vclk`, `venc`, `dac`) rather than a single mode object, so callers must compute consistent values before invoking it.
