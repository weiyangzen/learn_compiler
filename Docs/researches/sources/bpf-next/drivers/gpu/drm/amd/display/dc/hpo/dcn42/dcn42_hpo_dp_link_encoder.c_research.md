# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/dcn42/dcn42_hpo_dp_link_encoder.c

Source group: `group-001422-d29ae37ef05f`
Grouped report: `Docs/researches/groups/group-001422-d29ae37ef05f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hpo/dcn42/dcn42_hpo_dp_link_encoder.c`
- Purpose: DCN4.2 HPO DP link encoder wrapper with a trimmed `read_state` implementation.
- Important symbols: `dcn42_hpo_dp_link_enc_read_state` only reads 3 VC rows and 3 VC rate controls; function table reuses DCN31 behavior for most operations and DCN32 alt-mode check.
- Dependencies: builds on DCN31/DCN32 link encoder code and register helper macros.
- Integration role: generation-specific function table for newer hardware that appears to expose fewer SAT/VC counters in this implementation.
- Risks/study notes: the reduced state footprint is the main visible behavioral difference; if higher layers expect 4 entries, this specialization matters.
