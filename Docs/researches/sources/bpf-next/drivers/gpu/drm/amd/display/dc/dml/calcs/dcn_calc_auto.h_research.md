# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/calcs/dcn_calc_auto.h

Source group: `group-001397-4dcb9f1f6a76`
Grouped report: `Docs/researches/groups/group-001397-4dcb9f1f6a76_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/calcs/dcn_calc_auto.h`
- Purpose/integration: public prototypes for the four major DCN bandwidth-calculation passes.
- Key symbols/deps: includes `dc.h` and `dcn_calcs.h`; exposes the four functions operating on `struct dcn_bw_internal_vars`.
- Risks/study notes: thin header, but it defines the staged API boundary for any caller orchestrating DML computations.
