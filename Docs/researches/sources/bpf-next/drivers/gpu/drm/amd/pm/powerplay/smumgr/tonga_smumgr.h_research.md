# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/tonga_smumgr.h

Source group: `group-001597-bc3fd4696467`
Grouped report: `Docs/researches/groups/group-001597-bc3fd4696467_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/smumgr/tonga_smumgr.h`
- Purpose: declares Tonga-specific backend state and helper data structures used by `tonga_smumgr.c`.
- Important symbols/config: `ASICID_IS_TONGA_P` revision check, `struct tonga_pt_defaults`, MC timing/register representations (`tonga_mc_reg_entry`, `tonga_mc_reg_table`), and `struct tonga_smumgr` holding SMU table images plus cached defaults.
- Dependencies/integration: includes `smu72_discrete.h`, `smu7_smumgr.h`, and `smu72.h`; `struct tonga_smumgr` is the concrete object stored in `hwmgr->smu_backend`.
- Risks/study notes: fixed-size arrays mirror firmware ABI sizes, so layout drift would be fatal; `validflag` is only 16 bits, so MC-register validity tracking is bitmask-limited. This header is mainly a map of what persistent state the C file mutates.
