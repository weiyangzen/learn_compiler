# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v11_5_ppsmc.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v11_5_ppsmc.h`
- Purpose: PPSMC command map for SMU v11.5/Van Gogh.
- Important symbols/config: commands are more APU-centric: ISP tile power up/down, VCN/JPEG/CVIP power control, soft/hard min clock requests, power/thermal/current/voltage query messages, average time constant tuning, DRAM logging, DF pstate control, active WGP request/query, fast/slow PPT, and GFXOFF stats.
- Dependencies: numeric mailbox ABI only; intended to pair with v11.5 PMFW and driver-interface data tables.
- Integration role: operational control plane for runtime PM and telemetry queries on this generation.
- Risks: command IDs are densely packed and include renamed or repurposed slots (`spare1`, `spare2`). Some commands are query-style and some setters with MHz or percentage arguments; misuse would be hard to diagnose from this file alone.
- Study notes: the table shows how APU firmware exposes far more direct telemetry query commands than dGPU-oriented v11/v13 interfaces.
