# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_wrapper.h

Source group: `group-001417-82563c466081`
Grouped report: `Docs/researches/groups/group-001417-82563c466081_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_wrapper.h`
- Purpose: central external contract for DML2 configuration, callbacks, clocks, and public APIs.
- Important symbols: `dml2_soc_mall_info`, `dml2_dcn_clocks`, `dml2_dc_callbacks`, `dml2_dc_svp_callbacks`, clock-table override structs, `dml2_configuration_options`, and the create/validate/copy/reinit APIs.
- Dependencies: defines a large callback ABI over DC core types, resource types, SubVP helpers, and project/memory configuration.
- Integration role: this header is the main boundary between DC core code and the DML2 subsystem; most extensibility is callback-driven through this interface.
- Risks: the callback surface is broad and stateful, so module correctness depends heavily on external invariants; there is also an ABI-visible typo field `dram_chanel_width_bytes` that callers must match exactly.
- Study notes: the `svp_pstate`, `mall_cfg`, `bbox_overrides`, and `pmo` substructures are the key knobs when tracing why validation outcomes differ across SKUs/debug modes.
