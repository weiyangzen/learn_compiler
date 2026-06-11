# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_dcb.c

Source group: `group-002487-5231410be7ef`
Grouped report: `Docs/researches/groups/group-002487-5231410be7ef_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_dcb.c`
- Purpose: core DCB/DCBX implementation for i40e. It parses LLDP MIBs from firmware/NIC into `struct i40e_dcbx_config`, serializes config back into LLDP TLVs, chooses IEEE vs CEE paths based on firmware/MAC version, reads LLDP policy from NVM, and programs several DCB-related hardware registers.
- Important symbols: `i40e_lldp_to_dcb_config`, `i40e_aq_get_dcb_config`, `i40e_get_dcb_config`, `i40e_init_dcb`, `i40e_set_dcb_config`, `i40e_dcb_config_to_lldp`; helpers split by TLV family (`i40e_parse_ieee_*`, `i40e_parse_cee_*`, `i40e_add_ieee_*`); HW programming helpers (`i40e_dcb_hw_*`); NVM readers (`_i40e_read_lldp_cfg`, `i40e_read_lldp_cfg`).
- Dependencies/integration: depends on admin queue and NVM helpers (`i40e_aq_get_lldp_mib`, `i40e_aq_get_cee_dcb_config`, `i40e_aq_set_lldp_mib`, `i40e_read_nvm_module_data`, `i40e_aq_read_nvm`), register accessors `rd32/wr32`, and shared layout/constants from `i40e_dcb.h`. It is the translation layer between firmware LLDP/CEE representations, in-driver config structs, and direct port register programming.
- Risks/study notes: parsing trusts TLV layout heavily; several loops consume `buf[offset + 1/+2]` with minimal malformed-length defense. `i40e_dcb_hw_rx_up2tc_config` ORs new UP→TC fields into `I40E_PRTDCB_RUP2TC` without clearing old mappings first, so stale bits would matter if callers ever rewrite nonzero fields. CEE conversion maps “strict” priorities to `oper_num_tc - 1`, so study callers that provision queues/TC counts to ensure this synthetic mapping stays valid.
