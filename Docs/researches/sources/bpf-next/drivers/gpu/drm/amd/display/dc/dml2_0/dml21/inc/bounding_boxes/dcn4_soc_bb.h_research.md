# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/bounding_boxes/dcn4_soc_bb.h

Source group: `group-001413-904ddf8050a6`
Grouped report: `Docs/researches/groups/group-001413-904ddf8050a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/bounding_boxes/dcn4_soc_bb.h`
- Static SOC/IP capability definition for DCN4.01, with a richer multi-state clock/QoS model than the DCN42 table.
- Key content:
  - `dml2_socbb_dcn401`: multi-entry clock tables for UCLK/FCLK/DCFCLK/etc., DCN4x QoS parameters, large DRAM blackout/stutter timings, MALL size, VM settings, and mcache geometry.
  - `dml2_dcn401_max_ip_caps`: pipe/OTG/DSC counts, buffers, flip timing, SubVP/FAMS2 timing budgets.
  - `dml_dcn4_variant_a_soc_qos_params`: reusable DCN4x QoS preset including per-UCLK-DPM latency tables.
- Integration role: baseline SOC/IP input for DML2.1 on DCN4.01.
- Risks:
  - Like the DCN42 file, QoS content is duplicated between the standalone preset and the embedded SOC BB, which is easy to desynchronize.
  - The per-UCLK-DPM table is dense and state-indexed; any consumer assuming fewer/more states must align with DML2 core expectations exactly.
- Study note: this file is the clearest source for how DCN4x models urgent/non-urgent memory latency across UCLK states.
