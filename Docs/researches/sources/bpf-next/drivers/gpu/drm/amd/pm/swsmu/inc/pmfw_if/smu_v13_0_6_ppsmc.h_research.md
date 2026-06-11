# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_6_ppsmc.h

Source group: `group-001600-9deec17a03ca`
Grouped report: `Docs/researches/groups/group-001600-9deec17a03ca_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_6_ppsmc.h`
- Purpose: SMU v13.0.6 mailbox definitions for telemetry-heavy/server parts.
- Important symbols/config: near-match to v13.0.12 PPSMC but shorter: metrics/ECC retrieval, I2C transaction request, GMI/DFCstate controls, determinism, MCA dump, PLPD selection, throttling policy, reset SDMA, static metrics, reset VCN, plus reset/throttling/CTF/PLPD helper constants.
- Dependencies: pairs with v13.0.6 PMFW metrics tables.
- Integration role: management/control mailbox for datacenter-oriented PMFW.
- Risks: numbering leaves holes and later command additions (`0x59`, `0x5B`) without filling all earlier ranges; code should never assume contiguous command IDs.
- Study notes: easiest way to study is diff against `smu_v13_0_12_ppsmc.h`; v13.0.12 is effectively an expanded successor.
