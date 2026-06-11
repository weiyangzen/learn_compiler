# Research: sources/bpf-next/drivers/platform/x86/intel/pmc/mtl.c

Source group: `group-003086-014eee9b502a`
Grouped report: `Docs/researches/groups/group-003086-014eee9b502a_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmc/mtl.c`
Purpose: Meteor Lake multi-die platform description. Defines separate regmaps for SOCM, IOEP, and IOEM PMCs plus shared device D3 fixups.

Important symbols/configuration:
- `MTL_LPM_REG_INDEX[]` and PMT GUIDs `SOCP_LPM_REQ_GUID`, `IOEM_LPM_REQ_GUID`, `IOEP_LPM_REQ_GUID`.
- `mtl_socm_reg_map`, `mtl_ioep_reg_map`, `mtl_ioem_reg_map`: three different PMCs with different PFEAR/LPM layouts and MMIO lengths.
- `mtl_pmc_info_list[]`: SSRAM device-ID dispatch table for all supported Meteor Lake PMCs.
- `mtl_pmc_dev`: ties SSRAM, PMT requirement reads, DMU GUIDs, and D3 fixups together.

Dependencies:
- Uses shared `core.h` infrastructure and PMT/D3 helpers from `core.c`.
- Exports several `mtl_socm_*` arrays that later Arrow Lake files reuse.

Integration role:
- One of the first fully multi-PMC platforms handled through SSRAM plus PMT telemetry.
- Serves as a template and symbol provider for Arrow Lake.

Risks:
- Cross-file reuse means MTL bit-layout definitions become part of ARL behavior as well; incorrect reuse has wide blast radius.
- IOEM is declared `static const struct pmc_reg_map`, so only the local `pmc_info` list can reference it, unlike exported MTL SOCM/IOEP maps.

Study notes:
- This file is the main source for shared post-TGL low-power status maps.
- The product matrix comment explains why multiple IOE/PCH die variants exist with shared or near-shared tables.
