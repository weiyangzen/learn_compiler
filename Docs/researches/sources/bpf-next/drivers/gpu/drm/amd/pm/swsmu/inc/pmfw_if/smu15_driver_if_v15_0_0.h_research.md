# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu15_driver_if_v15_0_0.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu15_driver_if_v15_0_0.h`
- Purpose: SMU15 driver-interface header, largely mirroring the SMU14 APU-style interface but updated terminology for NPU/AIE.
- Important symbols/config: `DpmClocks_t`; `SmuMetrics_t` with `NpuclkFrequency`, `NpuBusy[8]`, `NpuPower`, `AieclkFrequency`, `NpuReads/Writes`; `Watermarks_t`, `CustomDpmSettings_t`, workload bits, and `TABLE_*` IDs.
- Dependencies: standalone data layout header intended to be included by SMU15 PMFW wrappers.
- Integration role: defines the table and metrics payloads exchanged between SMU15 firmware and host components.
- Risks: close similarity to SMU14 headers invites accidental cross-use, but field semantics changed (`IPU`/`MPIPU` became `NPU`/`AIE`, throttle residency fields changed names). Table numbering comments also differ slightly.
- Study notes: the safest way to understand generation drift is to diff this file against `smu14_driver_if_v14_0_0.h`; most structure is shared, but accelerator naming and telemetry semantics moved.
