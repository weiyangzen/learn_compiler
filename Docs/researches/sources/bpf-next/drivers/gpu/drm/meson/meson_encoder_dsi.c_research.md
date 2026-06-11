# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_encoder_dsi.c

Source group: `group-001707-b728f76b96be`
Grouped report: `Docs/researches/groups/group-001707-b728f76b96be_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_encoder_dsi.c`
- Purpose: DRM encoder bridge that connects Meson ENCL/VENC output to the DW MIPI DSI transceiver bridge.
- Key symbols/config: `struct meson_encoder_dsi`, bridge attach, atomic enable/disable, and probe/remove. Atomic enable programs ENCL mode, gamma, test/VFIFO bits, and disables an OSD matrix path.
- Dependencies/integration: Uses `meson_venc_mipi_dsi_mode_set()`, `meson_encl_load_gamma()`, and direct writes to ENCL/VPP registers. DT graph port 2 is treated as the DSI transceiver endpoint.
- Risks/study notes: No mode validation here; it assumes downstream DSI/DW-MIPI logic will constrain modes. Register programming is terse and hardware-specific, especially toggling `VPP_WRAP_OSD1_MATRIX_EN_CTRL`. The comment documents the expected final bridge chain and is a good topology anchor.
