# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_diag.h

Source group: `group-002487-5231410be7ef`
Grouped report: `Docs/researches/groups/group-002487-5231410be7ef_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_diag.h`
- Purpose: public declarations for the diagnostics module.
- Important symbols: `enum i40e_lb_mode`, `struct i40e_diag_reg_test_info`, extern `i40e_reg_list[]`, and prototypes for `i40e_diag_reg_test` / `i40e_diag_eeprom_test`.
- Dependencies/integration: includes `i40e_adminq_cmd.h` for loopback mode constants and forward-declares `struct i40e_hw`.
- Risks/study notes: this header is thin; the main thing to track is that `enum i40e_lb_mode` values are wired directly to adminq loopback constants, so it is effectively an ABI shim between diagnostics/control code and firmware command definitions.
