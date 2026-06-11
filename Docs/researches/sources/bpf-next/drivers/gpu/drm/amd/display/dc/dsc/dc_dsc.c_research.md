# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/dc_dsc.c

Source group: `group-001420-d27adef62e20`
Grouped report: `Docs/researches/groups/group-001420-d27adef62e20_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dsc/dc_dsc.c`
Purpose: central DSC policy/capability negotiation layer for AMD DC; it parses sink DPCD DSC caps, computes bandwidth, chooses slice counts/BPP, and emits `dc_dsc_config`. Key symbols: `dc_dsc_parse_dsc_dpcd`, `dc_dsc_compute_bandwidth_range`, `dc_dsc_compute_config`, `setup_dsc_config`, `intersect_dsc_caps`, `dc_dsc_get_policy_for_timing`, plus global policy toggles like `dsc_policy_max_target_bpp_limit`. Dependencies: DRM DP/DSC helpers for DPCD layout, DC fixed-point math, clock/resource managers, and per-generation encoder caps via `display_stream_compressor->funcs`; integration role is “software admission control” before hardware programming. Risks/study notes: several global mutable policy flags are process-wide; capability intersection only derives throughput from 1/2/4-slice sink caps before later handling 8/12/16, so study sink/encoder slice semantics carefully; `dec_num_slices()` increments when no caps are found despite comment saying decrement, which looks suspicious; 128b/132b and DSC overhead rules are selectively bypassable via debug/global knobs.
