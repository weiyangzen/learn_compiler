# Research: sources/bpf-next/drivers/platform/x86/intel/pmc/lnl.c

Source group: `group-003086-014eee9b502a`
Grouped report: `Docs/researches/groups/group-003086-014eee9b502a_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmc/lnl.c`
Purpose: Lunar Lake platform description for a newer SSRAM/PMT-based single-SOC PMC topology, plus blocker/substate metadata.

Important symbols/configuration:
- `LNL_LPM_REG_INDEX[]`: telemetry register mapping for substate requirements.
- `lnl_lpm_maps[]` and `lnl_blk_maps[]`: expose both live status maps and “blocker” views; many entries set `blk` to nonzero to mark blocker counters.
- `lnl_socm_reg_map`: enables LPM status, LTR ignore, substate blocker counters, and telemetry GUID `SOCM_LPM_REQ_GUID`.
- `lnl_pmc_info_list[]`: SSRAM device-ID routing for Lunar Lake SOCM.
- `lnl_d3_fixup()`, `lnl_resume()`, `lnl_core_init()`: force unbound NPU/IPU devices into D3 around init/resume.

Dependencies:
- Calls `pmc_core_set_device_d3()`, `generic_core_init()`, `cnl_suspend()`, `cnl_resume()`, `pmc_core_pmt_get_lpm_req()`.
- Consumes many generic register definitions from `core.h`.

Integration role:
- `lnl_pmc_dev` selects SSRAM discovery, PMT requirement reads, and debugfs substate requirement display via `pmc_core_substate_req_regs_fops`.

Risks:
- Many `pmc_bit_map` entries use `blk` metadata as a second meaning beyond simple bit decode; the distinction matters for blocker accounting and is easy to misuse.
- Only one SSRAM `pmc_info` entry is listed, so Lunar Lake assumes a single visible PMC topology.

Study notes:
- Lunar Lake is a transition point where blocker accounting becomes first-class.
- Compare with Panther/Wildcat: they reuse the same blocker-oriented core hooks but switch to block-counter telemetry rather than per-map LPM requirement tables.
