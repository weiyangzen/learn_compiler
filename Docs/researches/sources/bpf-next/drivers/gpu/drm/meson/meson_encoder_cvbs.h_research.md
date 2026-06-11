# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_encoder_cvbs.h

Source group: `group-001707-b728f76b96be`
Grouped report: `Docs/researches/groups/group-001707-b728f76b96be_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_encoder_cvbs.h`
- Purpose: Public declarations for the CVBS encoder glue and the small mode descriptor used to pair DRM timings with ENCI programming tables.
- Key symbols/config: `struct meson_cvbs_mode`, `MESON_CVBS_MODES_COUNT`, `meson_cvbs_modes[]`, `meson_encoder_cvbs_probe/remove()`.
- Dependencies/integration: Ties `meson_encoder_cvbs.c` to VENC mode data (`struct meson_cvbs_enci_mode`) defined elsewhere.
- Risks/study notes: The header is thin; the main thing to verify elsewhere is the ENCI mode table objects referenced by `meson_cvbs_modes`.
