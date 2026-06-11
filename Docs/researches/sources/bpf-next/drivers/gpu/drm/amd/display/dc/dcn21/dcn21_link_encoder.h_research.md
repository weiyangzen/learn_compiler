# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn21/dcn21_link_encoder.h

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn21/dcn21_link_encoder.h`
Header defines the `dcn21_link_encoder` wrapper with embedded `phy_seq_cfg`, plus extensive mask/register macros for PHY fuse, DP-alt, and soft-reset controls. It also declares the DCN21 DP-output enable override and constructor. Risks/study notes: `LINK_ENCODER_MASK_SH_LIST_DCN21` visibly mixes what look like register-address macros (`SRI`, `SR`) into a mask-list macro and references `id` without defining it, which is unusual enough to merit verification where this macro is expanded.
