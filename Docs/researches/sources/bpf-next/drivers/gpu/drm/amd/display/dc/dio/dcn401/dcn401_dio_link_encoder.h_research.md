# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn401/dcn401_dio_link_encoder.h

Source group: `group-001396-3e74a3a8b347`
Grouped report: `Docs/researches/groups/group-001396-3e74a3a8b347_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn401/dcn401_dio_link_encoder.h`
Purpose: DCN4.01 link-encoder header. Important symbols: `LINK_ENCODER_MASK_SH_LIST_DCN401` describes BE enable/clock fields plus the classic DP/AUX/HBR2/FEC bit inventory; prototypes expose construction, hw init, setup, DP enable, mode query, and DIG-enabled checks. Dependencies/integration: inherits from `dcn30_dio_link_encoder.h` but conceptually tracks the DCN35 BE-centric model. Risks/study notes: the prototype list contains `dcn401_get_dig_mode` twice; that is harmless in C headers but signals maintenance duplication.
