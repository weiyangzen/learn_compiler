# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c

Source group: `group-001449-0f7a1e675dc7`
Grouped report: `Docs/researches/groups/group-001449-0f7a1e675dc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c`
- Purpose: DCN3.6 runtime register-offset initializer, structurally identical to DCN351.
- Important symbols/configuration: `dmub_srv_dcn36_regs_init()` populates a `dmub_srv_dcn35_regs` from `dcn_3_6_0_*` headers while reusing the DCN35 field inventory.
- Dependencies/integration/risk/study notes: `dmub_srv.c` uses this only to adapt register addresses for `DMUB_ASIC_DCN36`; operational semantics remain DCN35. Study note: DCN36 is treated as “DCN35 plus new register map”, not a new functional backend.
