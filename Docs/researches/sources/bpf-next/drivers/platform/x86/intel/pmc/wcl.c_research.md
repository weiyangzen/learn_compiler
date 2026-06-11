# Research: sources/bpf-next/drivers/platform/x86/intel/pmc/wcl.c

Source group: `group-003086-014eee9b502a`
Grouped report: `Docs/researches/groups/group-003086-014eee9b502a_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmc/wcl.c`
Purpose: Wildcat Lake platform description, following the Panther Lake blocker-counter telemetry model with a different PCDN register layout.

Important symbols/configuration:
- `PCDN_LPM_REQ_GUID`: blocker telemetry GUID.
- `wcl_pcdn_reg_map`: enables LPM status, blocker maps, blocker counter count/offset, and shared latch/residency registers.
- Reuses exported PTL arrays `ptl_pcdp_clocksource_status_map`, `ptl_pcdp_vnn_req_status_3_map`, `ptl_pcdp_signal_status_map`.
- `wcl_pmc_dev`: SSRAM-based, uses `pmc_core_pmt_get_blk_sub_req()` and block-requirement debugfs view.

Dependencies:
- Shared core helpers plus PTL-exported maps from `ptl.c`.
- D3 fixup only targets `WCL_NPU_PCI_DEV`.

Integration role:
- Selected in `core.c` for Wildcat Lake CPUs and SSRAM telemetry PCI match table.
- Extends the PTL-style blocker telemetry architecture to a new die layout.

Risks:
- Cross-file reuse from PTL means some signal/clock/VNN layout is assumed identical.
- Some PFEAR and status entries are labeled `RSVD`; user-facing debug output may expose placeholders rather than meaningful IP names.

Study notes:
- Structurally very close to `ptl.c`; main differences are the tables and blocker count.
- If studying blocker telemetry, PTL and WCL should be read together.
