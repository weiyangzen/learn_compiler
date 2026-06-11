# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn10/dcn10_mpc.h

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn10/dcn10_mpc.h`
- Purpose: DCN1.0 MPC register schema and public helper declarations.
- Key symbols/config: register list macros for MPCC and output mux registers, `struct dcn10_mpc`, `TO_DCN10_MPC`, and declarations for the `mpc1_*` helper family.
- Dependencies: includes shared `mpc.h`.
- Integration/risk/study notes: important as register ABI metadata and as the place where reusable DCN1.0 helpers are surfaced for later generations.
