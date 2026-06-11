# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_mall_phantom.h

Source group: `group-001417-82563c466081`
Grouped report: `Docs/researches/groups/group-001417-82563c466081_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_mall_phantom.h`
- Purpose: public interface for the SubVP phantom/MALL helper module.
- Important symbols: exported APIs for MALL way calculation, phantom-pipe add/remove, static schedulability validation, and DRR schedulability; also defines `dml2_svp_helper_select_best_svp_candidate_params`.
- Dependencies: pulls in `dml2_dc_types.h` and `display_mode_core_structs.h`, so it sits at the boundary between DC state types and DML support structures.
- Integration role: lets wrapper/policy code invoke SubVP-specific transformations without exposing the implementation internals.
- Risks: the candidate-param struct is declared here but not used in the visible `.c`, suggesting either dead API surface or use elsewhere.
- Study notes: this header is small but semantically important because it defines the stable entry points for all phantom-pipe handling.
