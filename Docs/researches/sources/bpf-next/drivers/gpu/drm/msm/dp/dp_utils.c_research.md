# Research: sources/bpf-next/drivers/gpu/drm/msm/dp/dp_utils.c

Source group: `group-001718-79ed29217c9c`
Grouped report: `Docs/researches/groups/group-001718-79ed29217c9c_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_utils.c`
- Purpose: utility helpers for SDP header parity generation and packing.
- Important symbols/configuration: `msm_dp_utils_get_g0_value()`, `msm_dp_utils_get_g1_value()`, and `msm_dp_utils_calculate_parity()` implement nibble-based parity generation; `msm_dp_utils_pack_sdp_header()` packs four header bytes plus parity into two 32-bit words.
- Dependencies/integration: used by `dp_panel.c` when programming VSC SDP payload headers into generic SDP registers.
- Risks: parity math is compact and hardware-format specific; wrong bit ordering would produce syntactically invalid SDPs while looking superficially correct.
- Study notes: this file is small but relevant for YUV420/VSC support added in newer hardware paths.
