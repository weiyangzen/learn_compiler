# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_encoder_dsi.h

Source group: `group-001707-b728f76b96be`
Grouped report: `Docs/researches/groups/group-001707-b728f76b96be_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_encoder_dsi.h`
- Purpose: Export probe/remove entry points for the DSI encoder bridge.
- Key symbols/config: `meson_encoder_dsi_probe()` and `meson_encoder_dsi_remove()`.
- Dependencies/integration: Consumed by the main Meson DRM driver when assembling encoder blocks.
- Risks/study notes: No data structures or policy here; all behavior is in the `.c` file.
