# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_12_ppsmc.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_12_ppsmc.h`
- Purpose: SMU v13.0.12 mailbox map for server/HPC parts with heavy telemetry, MCA, RAS, and throttling-policy support.
- Important symbols/config: commands for metrics/ECC tables, DFCstate, GMI power-down hysteresis/control, GFXOFF entry/exit, determinism mode, STB logging, MCA count/dump, PLPD selection, PM log sampling, phase detect tuning, bad-page and RAS queries, timestamps, static/system metrics, fast PPT. Also reset/throttling/thermal mode constants and `typedef` aliases for result/message types.
- Dependencies: uses table structs from the paired PMFW header and auxiliary headers like v15.0.8-style MCA payloads conceptually, but none are included directly.
- Integration role: operational ABI for diagnostics and management, far beyond simple clock control.
- Risks: sparse numbering with absent values means generation-specific firmware dispatch table must match exactly. Several commands return tables whose schema version must be checked separately.
- Study notes: this is one of the most management-heavy PPSMC headers. Group study into telemetry, RAS/MCA, throttling policy, and reset/recovery.
