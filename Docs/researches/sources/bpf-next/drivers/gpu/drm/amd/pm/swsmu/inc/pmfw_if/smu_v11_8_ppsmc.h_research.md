# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v11_8_ppsmc.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v11_8_ppsmc.h`
- Purpose: SMU v11.8 mailbox message definitions.
- Important symbols/config: command set is narrower and performance-focused: driver table addresses, core/GFX clock requests/queries, telemetry start/stop/clear, core enable mask, CAC weight operations, soft min/max CCLK, force/unforce GFX freq/VID, and feature query.
- Dependencies: depends on separate table-layout headers for transferred payloads.
- Integration role: low-level host control protocol for v11.8 firmware, especially around clock arbitration and telemetry.
- Risks: many reserved slots (`Rsvd1/2/3`) indicate fixed numbering with unavailable commands; do not compact or renumber in consumer code.
- Study notes: compare with v11.5 to see the shift from multimedia/APU controls toward server-like clock and power experiments.
