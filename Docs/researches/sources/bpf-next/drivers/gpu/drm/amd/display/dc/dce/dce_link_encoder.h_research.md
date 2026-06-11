# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_link_encoder.h

Source group: `group-001391-3c7e0459a6bb`
Grouped report: `Docs/researches/groups/group-001391-3c7e0459a6bb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_link_encoder.h`
- Purpose: register/field schema and public interface for `dce110_link_encoder`.
- Important symbols: `AUX_REG_LIST`, `HPD_REG_LIST`, `LE_*_REG_LIST` macros per generation, register structs `dce110_link_enc_registers`, `dce110_link_enc_aux_registers`, `dce110_link_enc_hpd_registers`, and wrapper struct `dce110_link_encoder`.
- Dependencies/integration: depends on `link_encoder.h`; this header is the contract between ASIC-specific register tables and the implementation in `dce_link_encoder.c`.
- Risks/study notes: multiple reg-list variants differ subtly by generation (`DCE60`, `DCE80`, `DCE100`, `DCE110`, `DCE120`), so wrong table selection would misaddress hardware. `dce110_link_encoder_validate_wireless_output` is declared here but not defined in the provided source subset.
