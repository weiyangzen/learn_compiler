# Research: sources/bpf-next/drivers/gpu/drm/msm/registers/display/sfpb.xml

Source group: `group-001727-59051c4729e3`
Grouped report: `Docs/researches/groups/group-001727-59051c4729e3_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/registers/display/sfpb.xml`
- Purpose: Tiny register database for the SFPB block, exposing a gate for AHB arbiter master port enablement.
- Important symbols/config: `SFPB` domain, enum `sfpb_ahb_arb_master_port_en`, and `GPREG.MASTER_PORT_EN` at offset `0x0058`.
- Dependencies/integration: Imported by `display/msm.xml`; generator turns this into symbolic constants/macros for low-level driver or tooling use.
- Risks/study notes: Very narrow coverage; likely only the subset required by current consumers, not a full SFPB model.
