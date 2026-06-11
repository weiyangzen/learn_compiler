# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/dml_top_soc_parameter_types.h

Source group: `group-001414-7e58d6950992`
Grouped report: `Docs/researches/groups/group-001414-7e58d6950992_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/dml_top_soc_parameter_types.h`
- Purpose: describes SoC/IP characterization inputs: clock tables, DRAM/channel properties, QoS parameters, derate tables, power-management blackout timings, vmin limits, and exposed IP capabilities.
- Important symbols: `DML_MAX_CLK_TABLE_SIZE`, `dml2_soc_qos_parameters`, `dml2_soc_power_management_parameters`, `dml2_soc_state_table`, `dml2_soc_bb`, and `dml2_ip_capabilities`. The QoS union is selected by `enum dml2_qos_param_type`.
- Dependencies/integration: includes `dml2_external_lib_deps.h`; `dml2_soc_bb` and `dml2_ip_capabilities` are copied into the core instance during `core_dcn4_initialize`/`core_dcn42_initialize`, then used throughout mode support/programming.
- Risks: `qos_params` is a tagged union, so `qos_type` must match the populated branch; fixed-size clock arrays require `num_clk_values` discipline; `#define ENABLE_WCK` is unconditional in this header, which may affect compile-time feature assumptions elsewhere.
- Study notes: `dml2_soc_bb` is the main initialization payload. The later DCN4 source file patches between `dml2_ip_capabilities` and internal `dml2_core_ip_params`, so fields common to both are especially important.
