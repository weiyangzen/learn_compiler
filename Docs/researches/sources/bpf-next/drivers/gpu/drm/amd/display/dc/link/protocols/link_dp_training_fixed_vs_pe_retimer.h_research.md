# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_fixed_vs_pe_retimer.h

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_fixed_vs_pe_retimer.h`
- Purpose: declaration surface for the fixed-VS/PE retimer training path and vendor lane-setting helpers.
- Key symbols: `dp_perform_fixed_vs_pe_training_sequence()`, `dp_fixed_vs_pe_set_retimer_lane_settings()`, `dp_fixed_vs_pe_read_lane_adjust()`.
- Dependencies: includes common training types.
- Integration/risk/study notes: the dedicated header reinforces that this retimer logic is a separately selectable backend, not a small variation of the default flow.
