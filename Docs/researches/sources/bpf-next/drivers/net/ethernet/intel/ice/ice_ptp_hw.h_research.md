# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_ptp_hw.h

Source group: `group-002504-c0ac7e45c245`
Grouped report: `Docs/researches/groups/group-002504-c0ac7e45c245_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_ptp_hw.h`
Purpose: public interface and register/constant contract for the ICE PTP hardware layer.

Important symbols/configuration:
- Operation enums: `enum ice_ptp_tmr_cmd`, `enum ice_ptp_link_spd`, `enum ice_ptp_fec_mode`, `enum ice_eth56g_link_spd`, `enum eth56g_res_type`.
- Calibration/config structs: `ice_time_ref_info_e82x`, `ice_vernier_info_e82x`, `ice_eth56g_mac_reg_cfg`, `ice_cgu_pin_desc`, `ice_phy_reg_info_eth56g`.
- Inline helpers tie capabilities to timing constants: `ice_e82x_time_ref`, `ice_set_e82x_time_ref`, `ice_e82x_pll_freq`, `ice_e82x_nominal_incval`, `ice_get_base_incval`.
- Register maps/macros define ABI-like hardware layout for E82x, E810/E830, and ETH56G families.
- Exported API covers timer commands, timestamp retrieval/clearing, PHC init, offset config, representable CGU pin metadata, and interrupt setup.

Dependencies:
- Linux `dpll.h`.
- `struct ice_hw` capabilities fields and many macros/types from the broader ICE driver.
- External constant tables: `eth56g_mac_cfg`, `eth56g_phy_res`, `e82x_time_ref`, `e822_vernier`.

Integration role:
- Shared contract between `ice_ptp_hw.c` and callers. It centralizes family-specific register definitions and exposes only the operations other ICE modules should use.

Risks:
- Header is effectively part of the hardware programming ABI; changing macro values or enum ordering would break register access logic.
- Duplicate `E810C_QSFP_C827_0_HANDLE` / `_1_HANDLE` definitions appear twice, which is harmless if identical but is maintenance debt.
- Many bitfield macros encode non-obvious register layouts; misuse is easy without the companion implementation.

Study notes:
- Use this as the map before reading `ice_ptp_hw.c`.
- The split between E82x and ETH56G is explicit in both enums and register namespaces.
- `ice_get_base_incval` is a good quick summary of family timing models.
