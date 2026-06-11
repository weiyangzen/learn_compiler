# Research: sources/bpf-next/drivers/platform/x86/intel/pmc/ptl.c

Source group: `group-003086-014eee9b502a`
Grouped report: `Docs/researches/groups/group-003086-014eee9b502a_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmc/ptl.c`
Purpose: Panther Lake platform description with blocker-counter telemetry model and SSRAM discovery.

Important symbols/configuration:
- `PCDP_LPM_REQ_GUID`: PMT GUID for blocker requirements.
- `ptl_pcdp_lpm_maps[]` vs `ptl_pcdp_blk_maps[]`: separate views for status bits and blocker counters.
- `ptl_pcdp_reg_map`: adds `num_s0ix_blocker`, `blocker_req_offset`, and selects `pmc_core_pmt_get_blk_sub_req()` rather than normal LPM requirement parsing.
- `ptl_pmc_dev`: uses `pmc_core_substate_blk_req_fops` for debugfs display.

Dependencies:
- Builds on shared constants and reuses some LNL/PTL-exported arrays via `core.h`.
- Calls shared D3 and suspend/resume helpers.

Integration role:
- First visible platform here that uses block-counter telemetry instead of per-map PMT requirement registers.
- Provides a new pattern that Wildcat Lake follows.

Risks:
- `ltr_ignore_max` is set to `LNL_NUM_IP_IGN_ALLOWED`; compatibility is assumed.
- Blocker counter interpretation depends on `blk` fields embedded across many maps; mapping mistakes would distort requirement display rather than hard-fail.

Study notes:
- Compare `sub_req = pmc_core_pmt_get_blk_sub_req` here against `pmc_core_pmt_get_lpm_req` on MTL/LNL/ARL to understand the two telemetry models.
- `Copyright (c) 2025` signals this is newer than most other platform files.
