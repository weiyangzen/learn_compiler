# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn201/dcn201_mpc.h

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn201/dcn201_mpc.h`
Header defines the DCN201 MPC register/field additions for output rate and flow control, plus the `dcn201_mpc` container. It reuses DCN2 MPC register lists and only appends the new mux fields. Study note: this file makes clear the generational delta is small and centered on DWB-facing output pacing.
