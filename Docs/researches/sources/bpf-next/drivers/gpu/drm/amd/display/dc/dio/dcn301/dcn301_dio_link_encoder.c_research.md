# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn301/dcn301_dio_link_encoder.c

Source group: `group-001396-3e74a3a8b347`
Grouped report: `Docs/researches/groups/group-001396-3e74a3a8b347_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn301/dcn301_dio_link_encoder.c`
Purpose: DCN3.01 link-encoder constructor/vtable with a smaller capability model than DCN3.0. Important symbols: `dcn301_link_enc_funcs` largely mirrors DCN30, and `dcn301_link_encoder_construct` maps transmitter-to-preferred-engine and imports only HBR2/HBR3/HDMI6G/USB-C bits from VBIOS. Dependencies/integration: reuses `enc3_hw_init` from DCN30 and the same DCN10/DCN20 operational helpers, so this file mainly customizes construction-time capability wiring. Risks/study notes: unlike DCN30/DCN31/DCN32, it does not import DP2/UHBR capability bits, so any study of generation deltas should treat 3.01 as a deliberate feature subset rather than a cosmetic fork.
