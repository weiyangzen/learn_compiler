# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn30/dcn30_dio_link_encoder.c

Source group: `group-001396-3e74a3a8b347`
Grouped report: `Docs/researches/groups/group-001396-3e74a3a8b347_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn30/dcn30_dio_link_encoder.c`
Purpose: DCN3 link-encoder implementation that mostly reuses DCN10/DCN20 helpers and provides DCN3-specific construction and hardware AUX init. Important symbols: `dcn30_link_enc_funcs` wires the vtable, `dcn30_link_encoder_construct` fills the base object and imports VBIOS capability bits including DP2/UHBR support, and `enc3_hw_init` programs AUX PHY defaults plus legacy `TMDS_CTL0`. Dependencies/integration: depends on `link_encoder.h`, `stream_encoder.h`, BIOS capability callbacks, register helper macros, and DCN10/DCN20 helper functions; it is the bridge from board/VBIOS-described capabilities into runtime encoder policy. Risks/study notes: capability state is partly defaulted before VBIOS override, so failed BIOS queries leave a fallback profile; AUX magic constants are hard-coded and shared across generations, which makes silicon-specific divergence easy to miss.
