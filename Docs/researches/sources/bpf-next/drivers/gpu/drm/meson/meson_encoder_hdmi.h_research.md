# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_encoder_hdmi.h

Source group: `group-001707-b728f76b96be`
Grouped report: `Docs/researches/groups/group-001707-b728f76b96be_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_encoder_hdmi.h`
- Purpose: Export probe/remove entry points for the HDMI encoder bridge.
- Key symbols/config: `meson_encoder_hdmi_probe()` and `meson_encoder_hdmi_remove()`.
- Dependencies/integration: Used by the parent Meson DRM driver to instantiate HDMI output support.
- Risks/study notes: No policy here; useful mainly as the integration surface for the top-level driver.
