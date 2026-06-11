# Research: sources/bpf-next/drivers/platform/x86/intel/pmc/arl.c

Source group: `group-003086-014eee9b502a`
Grouped report: `Docs/researches/groups/group-003086-014eee9b502a_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmc/arl.c`
Purpose: Arrow Lake platform description layer for `intel_pmc_core`. It contributes Arrow Lake-specific register maps, telemetry GUID selection, PCI device D3 fixups, and `pmc_dev_info` instances for regular and H/U variants.

Important symbols/configuration:
- `ARL_LPM_REG_INDEX[]`: per-mode PMT telemetry register indices used by `pmc_core_pmt_get_lpm_req()`.
- `arl_socs_reg_map` and `arl_pchs_reg_map`: full SoC-S and PCH-S `pmc_reg_map` descriptions, including PFEAR, LTR, LPM, residency, latch, and telemetry GUID offsets.
- `arl_pmc_info_list[]`: SSRAM device-ID to regmap dispatch for IOEP / SOCS / PCHS / SOCM PMCs.
- `arl_pmc_dev` vs `arl_h_pmc_dev`: select PMC PCI function, default primary map, DMU GUIDs, and init/resume hooks.

Dependencies:
- Heavy reuse of shared constants/types from `core.h`.
- Reuses Meteor Lake maps such as `mtl_socm_*` and `mtl_ioep_reg_map`.
- Runtime hooks call `generic_core_init()`, `cnl_suspend()`, `cnl_resume()`, `pmc_core_pmt_get_lpm_req()`, and `pmc_core_set_device_d3()` from `core.c`.

Integration role:
- Selected by `intel_pmc_core_ids[]` in `core.c` for Arrow Lake CPUs.
- Supplies SSRAM-aware multi-PMC layout and PMT telemetry GUIDs so core code can expose debugfs state and low-power requirements across dies.

Risks:
- Several maps mix Arrow Lake-local arrays with reused Meteor Lake arrays; correctness depends on identical bit layout assumptions.
- `arl_pchs_reg_map` reuses `ext_arl_socs_pfear_map` and `ARL_SOCS_PPFEAR_NUM_ENTRIES`, so PFEAR compatibility is assumed rather than independently described here.
- D3 fixups act only on unbound PCI devices; if firmware or later drivers depend on these devices staying active, suspend behavior becomes platform-sensitive.

Study notes:
- This file is mostly declarative data. The main logic is the D3 fixup and init/resume wrappers.
- Arrow Lake H/U differs mainly by `pci_func`, default map, DMU GUID list, and PCI IDs sent to `pmc_core_set_device_d3()`.
