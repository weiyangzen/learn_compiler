# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_diag.c

Source group: `group-002487-5231410be7ef`
Grouped report: `Docs/researches/groups/group-002487-5231410be7ef_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_diag.c`
- Purpose: low-level diagnostics for register pattern testing and EEPROM/NVM checksum validation.
- Important symbols: `i40e_diag_reg_pattern_test`, exported `i40e_reg_list[]`, `i40e_diag_reg_test`, `i40e_diag_eeprom_test`.
- Dependencies/integration: uses `rd32/wr32`, debug logging via `i40e_debug`, and NVM helpers `i40e_read_nvm_word` / `i40e_validate_nvm_checksum`. `i40e_reg_list` encodes per-register masks, element counts, and strides.
- Risks/study notes: register tests save/restore original register values, but they still actively write hardware registers and therefore assume the chosen masks are safe in the current context. Dynamic resource sizing uses `hw->func_caps.num_tx_qp` and `num_msix_vectors`; reading failures there could change test coverage.
