# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/calcs_logger.h

Source group: `group-001377-12754a7ae67f`
Grouped report: `Docs/researches/groups/group-001377-12754a7ae67f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/calcs_logger.h`
- Purpose: header-local debug dump helpers for AMD display bandwidth calculator state. `print_bw_calcs_dceip`, `print_bw_calcs_vbios`, and `print_bw_calcs_data` serialize large input/result structs to `DC_LOG_BANDWIDTH_CALCS`.
- Important symbols/config: `DC_LOGGER` aliases `ctx->logger`; logging depends on `DC_LOG_BANDWIDTH_CALCS`. Fixed-point fields are rendered through `bw_fixed_to_int`. Array traversal is driven by `maximum_number_of_surfaces`, hardcoded `3 x 8` matrices, and a 6-entry urgent-latency array.
- Dependencies: requires visible definitions for `struct dc_context`, `bw_calcs_dceip`, `bw_calcs_vbios`, `bw_calcs_data`, `bw_fixed_to_int`, `maximum_number_of_surfaces`, and the logging macro. No includes appear here, so this header relies on prior include ordering.
- Integration role: pure observability/support code for bandwidth-model bring-up or regression triage; it exposes internal calculator state without changing behavior.
- Risks: functions are `static` in a header, so every including translation unit gets its own copy; log volume is extremely high; formatting is manually maintained and easy to desynchronize from struct layout; `print_bw_calcs_vbios` logs `memory_type` twice; `%d` is used for many `uint32_t` fields; `DC_LOGGER` is defined but not used in this snippet.
- Study notes: the file is effectively a schema map of the bandwidth model. `bw_calcs_data` appears to mix global knobs, per-surface state, and multi-scenario timing matrices, which is useful for reconstructing the calculator’s data model.
