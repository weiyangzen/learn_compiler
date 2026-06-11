# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn30/dcn30_dio_link_encoder.h

Source group: `group-001396-3e74a3a8b347`
Grouped report: `Docs/researches/groups/group-001396-3e74a3a8b347_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn30/dcn30_dio_link_encoder.h`
Purpose: DCN3 link-encoder register layout/header. Important symbols: `LE_DCN3_REG_LIST`, `LINK_ENCODER_MASK_SH_LIST_DCN30`, and `DPCS_DCN3_MASK_SH_LIST` define the register and bitfield inventory, including TMDS DC balancer and RDPCS/alt-mode-related fields; prototypes expose `dcn30_link_encoder_construct`, `enc3_hw_init`, and validation. Dependencies/integration: inherits from `dcn20_link_encoder.h`, so later implementations can specialize only the changed tables. Risks/study notes: the header is largely ABI/config metadata; accuracy of the mask lists is critical because the C implementation assumes these names map 1:1 onto register helper macros.
