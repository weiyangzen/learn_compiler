# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/bounding_boxes/dcn42_soc_bb.h

Source group: `group-001413-904ddf8050a6`
Grouped report: `Docs/researches/groups/group-001413-904ddf8050a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/bounding_boxes/dcn42_soc_bb.h`
- Static SOC/IP capability definition for DCN4.2, plus a reusable QoS preset and a DDR5 power-management variant.
- Key content:
  - `dml2_socbb_dcn42`: clock table, QoS derates, PM blackout/stutter timings, vmin limit, VM page sizes, bus widths, mcache geometry, and max FCLK-for-UCLK-DPM.
  - `dml2_dcn42_max_ip_caps`: pipe/OTG/DSC counts, buffer sizes, max flip timing, SubVP/FAMS2 timing constants.
  - `dml_dcn42_variant_a_soc_qos_params`: standalone QoS preset duplicating much of the SOC BB QoS block.
- Integration role: feeds DML2.1 instance initialization for DCN42 when native SOC bounding-box construction or static tables are used.
- Risks:
  - `dcn42_ddr5_power_management_parameters` is a non-`static`, non-`const` definition in a header, which can create multiple-definition link failures if included by more than one translation unit.
  - QoS data is duplicated in both `dml_dcn42_variant_a_soc_qos_params` and `dml2_socbb_dcn42.qos_parameters`, creating drift risk.
- Study note: compare this with `dcn4_soc_bb.h`; DCN42 uses `dml2_qos_param_type_dcn3`, not `dcn4x`, despite being a newer project.
