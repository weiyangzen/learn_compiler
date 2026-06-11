# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c

Source group: `group-001449-0f7a1e675dc7`
Grouped report: `Docs/researches/groups/group-001449-0f7a1e675dc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c`
- Purpose: DCN3.5.1 runtime register-offset initializer only.
- Important symbols/configuration: `dmub_srv_dcn351_regs_init()` fills a `dmub_srv_dcn35_regs` table using `dcn_3_5_1_*` headers and the shared `DMUB_DCN35_*` macro lists.
- Dependencies/integration/risk/study notes: `dmub_srv.c` swaps only the `init_reg_offsets` hook for `DMUB_ASIC_DCN351`; all functional behavior remains DCN35. Main risk is silent incompatibility if 3.5.1 introduces semantic differences not reflected in shared DCN35 function code.
