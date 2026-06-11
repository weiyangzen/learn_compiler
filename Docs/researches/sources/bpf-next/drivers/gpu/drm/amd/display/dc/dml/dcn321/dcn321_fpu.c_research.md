# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn321/dcn321_fpu.c

Source group: `group-001410-c1c650839c68`
Grouped report: `Docs/researches/groups/group-001410-c1c650839c68_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn321/dcn321_fpu.c`
This is the DCN3.21 floating-point bounding-box/policy layer: it defines hardcoded default IP/SOC tables (`dcn3_21_ip`, `dcn3_21_soc`), builds synthetic clock states, applies debug/VBIOS/PMFW overrides, and reinitializes DML in `dcn321_update_bw_bounding_box_fpu()`. Key helpers are bandwidth-table construction and cleanup (`get_optimal_ntuple`, `calculate_net_bw_in_kbytes_sec`, sorted insertion/removal, duplicate pruning, `build_synthetic_soc_states`) plus a legacy path that derives DCFCLK/UCLK pairings explicitly. Integration is with `struct dc`, clock manager data, VBIOS limits, MALL sizing, and both DML1/DML2 override plumbing; risks are mutable global tables, mixed units (ns/us/MHz/MTS), float-equality ordering for “same bandwidth” states, and a lot of SKU policy encoded as imperative heuristics rather than validated data.
