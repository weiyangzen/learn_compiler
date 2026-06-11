# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn21/dcn21_link_encoder.c

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn21/dcn21_link_encoder.c`
DCN2.1 link encoder adds explicit PHY acquisition/release and a local MPLL configuration table (`dcn21_mpll_cfg_ref[]`) for DP rates RBR/HBR/HBR2/HBR3. Key logic is `update_cfg_data()`, `dcn21_link_encoder_acquire_phy()`, `dcn21_link_encoder_release_phy()`, and the DP enable/disable overrides that either defer to VBIOS execution or program the encoder directly when `avoid_vbios_exec_table` is set. Risks/study notes: USB-C alt-mode handshaking is timing-sensitive and uses `udelay(40)`, failure paths can leak an acquired PHY if `update_cfg_data()` fails after acquisition, and most of the actual PHY programming still lives in inherited helpers.
