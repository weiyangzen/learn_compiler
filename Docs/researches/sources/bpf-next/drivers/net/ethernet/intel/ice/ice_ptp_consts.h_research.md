# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_ptp_consts.h

Source group: `group-002503-ce86b42187a4`
Grouped report: `Docs/researches/groups/group-002503-ce86b42187a4_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_ptp_consts.h`
Purpose: hardware constant tables for PTP-capable PHY/MAC families, especially ETH56G and E82x timing calibration. This is calibration/config data, not control logic.

Important symbols/configuration:
- `eth56g_phy_res`: base addresses and strides for ETH56G PTP/XPCS/MAC/GPCS register spaces.
- `eth56g_mac_cfg`: per-link-speed MAC timing/offset configuration for ETH56G, including block timing, mode selectors, marker/codeword delays, Tx/Rx offsets, and one-step timing adjustments.
- `e82x_time_ref`: reference-clock-dependent PLL frequency and nominal increment values for source clock programming.
- `e822_vernier`: per-link-speed Vernier calibration constants for E82x, including PAR/PCS/reed-solomon gearbox clocks, fixed delays, and divisors.

Dependencies:
- Relies on struct/enum definitions from headers not shown here, such as `ice_phy_reg_info_eth56g`, `ice_eth56g_mac_reg_cfg`, `ice_time_ref_info_e82x`, `ice_vernier_info_e82x`, and speed/resource enums.
- Consumed by lower-level PTP hardware programming code, not by the high-level control path directly shown in `ice_ptp.c`.

Integration role:
- Supplies the numeric hardware model that PHY/MAC setup code needs to compute timestamp offsets and clock increments correctly across speeds and reference inputs.
- Separates device characterization data from runtime control logic, which makes family/speed support table-driven.

Risks:
- These are hard-coded silicon-specific values; any mismatch against actual hardware stepping/spec would create systematic timestamp bias rather than obvious failures.
- Arrays are indexed by enums, so enum/table drift is a maintenance hazard.
- The file defines non-`static` `const` objects in a header; correctness depends on how it is included/compiled elsewhere.

Study notes:
- Treat this as the calibration database behind the higher-level APIs.
- If researching timestamp accuracy issues, correlate runtime path in `ice_ptp.c` with the specific speed/reference entries used here.
