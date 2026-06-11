# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/link_encoder.h

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/link_encoder.h`
- Purpose: declares the low-level link encoder interface for HDMI/DP/LVDS/analog output and newer HPO DP link encoders.
- Important symbols: `encoder_init_data`, `encoder_feature_support` bitfield flags, `link_encoder`/`link_encoder_funcs`, `link_enc_assignment`, DP2 training/test enums, `hpo_dp_link_encoder` and its vtable.
- Dependencies/integration: depends on graphics object IDs, signal/DC types, link training/settings, MST allocation tables, and pipe context types; resource management code assigns these encoders to links/streams.
- Risks/study notes: assignment and alt-mode handling are stateful and easy to desynchronize; many callbacks affect PHY state directly, so wrong call order can break training/FEC/MST; `link_enc_assignment` uses engine ID rather than PHY ID, which matters for DPIA mapping logic.
