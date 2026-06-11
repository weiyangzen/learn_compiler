# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn301/dcn301_dio_link_encoder.h

Source group: `group-001396-3e74a3a8b347`
Grouped report: `Docs/researches/groups/group-001396-3e74a3a8b347_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn301/dcn301_dio_link_encoder.h`
Purpose: DCN3.01 link-encoder header. Important symbols: `LE_DCN301_REG_LIST`, `LINK_ENCODER_MASK_SH_LIST_DCN301`, and `DPCS_DCN301_MASK_SH_LIST` describe the register map, including FRL/data-swap-related DPCS bits absent in earlier headers; prototype exposes `dcn301_link_encoder_construct` and reuses `enc3_hw_init`. Dependencies/integration: layered on `dcn20_link_encoder.h`, but tuned to DCN301-specific register naming. Risks/study notes: the header suggests HDMI FRL-awareness via DPCS mask fields even though the visible C file still delegates most work to older helpers; that mismatch is worth tracking when following later generation enablement.
