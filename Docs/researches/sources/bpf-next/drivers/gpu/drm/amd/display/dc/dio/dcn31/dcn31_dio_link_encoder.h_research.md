# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn31/dcn31_dio_link_encoder.h

Source group: `group-001396-3e74a3a8b347`
Grouped report: `Docs/researches/groups/group-001396-3e74a3a8b347_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn31/dcn31_dio_link_encoder.h`
Purpose: DCN3.1 link-encoder register header and API surface. Important symbols: `LE_DCN31_REG_LIST` adds `DP_DPHY_INTERNAL_CTRL` and per-link `DIO_LINKx_CNTL` registers; `LINK_ENCODER_MASK_SH_LIST_DCN31` adds AUX, FEC, and DIO mux fields; `DPCS_DCN31_MASK_SH_LIST` is a large RDPCS PHY programming inventory; public APIs include minimal construction, DP/DPIA routing control, alt-mode queries, and link-cap limiting. Dependencies/integration: extends DCN30 headers and provides the register schema needed by the new C logic. Risks/study notes: this is one of the densest hardware-description headers here; any port/rebase error in mask definitions would affect training, alt-mode, and PHY sequencing across many paths.
