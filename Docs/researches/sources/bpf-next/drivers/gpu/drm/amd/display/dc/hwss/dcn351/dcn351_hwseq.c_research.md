# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn351/dcn351_hwseq.c

Source group: `group-001429-9b0dec7a4ae2`
Grouped report: `Docs/researches/groups/group-001429-9b0dec7a4ae2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn351/dcn351_hwseq.c`
- Purpose: small DCN3.5.1 override layer that adjusts PG decision propagation and the exact ONO power-up/power-down ordering on top of DCN3.5 behavior.
- Important symbols/configuration: `dcn351_calc_blocks_to_gate/ungate()` call the DCN3.5 calculators and then force lower HUBP/DPP instances to follow the highest active one; `dcn351_hw_block_power_up/down()` interleave HUBP/DPP and DSC sequencing in a fixed pipe-order pass.
- Dependencies/integration: directly depends on `dcn35_calc_blocks_to_gate/ungate()` and `pg_cntl` function pointers; no new feature domains are introduced, only sequencing changes.
- Risks/study notes: this file is effectively a policy patch over DCN3.5 PG ordering; if display power issues differ between 3.5 and 3.5.1, this is the first place to compare because the behavior changes are narrow but high impact.
