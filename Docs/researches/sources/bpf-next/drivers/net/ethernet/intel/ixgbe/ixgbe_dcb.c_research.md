# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb.c

Source group: `group-002519-392f030aeeff`
Grouped report: `Docs/researches/groups/group-002519-392f030aeeff_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb.c`
- Purpose: device-agnostic Data Center Bridging logic: credit calculation, config unpacking, UP-to-TC mapping helpers, and MAC-family dispatch to 82598 vs 82599+ hardware programming backends.
- Important symbols/configuration: `ixgbe_ieee_credits` for IEEE ETS credit derivation; `ixgbe_dcb_calculate_tc_credits` for CEE-style credits; unpack helpers (`ixgbe_dcb_unpack_*`); `ixgbe_dcb_get_tc_from_up`; hardware dispatchers `ixgbe_dcb_hw_config`, `ixgbe_dcb_hw_pfc_config`, `ixgbe_dcb_hw_ets`, `ixgbe_dcb_hw_ets_config`, `ixgbe_dcb_read_rtrup2tc`.
- Dependencies: `struct ixgbe_dcb_config` from `ixgbe_dcb.h`; per-generation config functions from `ixgbe_dcb_82598.h` and `ixgbe_dcb_82599.h`; `hw->mac.type` for dispatch.
- Integration role: translates netlink/admin-facing DCB policy into hardware-neutral arrays and then into device-specific register programming calls.
- Risks: credit math is integer-based and intentionally clamps tiny bandwidth shares; misconfigured percentages can collapse to minimum credit behavior. `ixgbe_dcb_get_tc_from_up` defaults to TC0 if no higher TC matches, which is reasonable but important when reading behavior from partial mappings.
- Study notes: understand the distinction between CEE config (`ixgbe_dcb_config`) and IEEE ETS (`struct ieee_ets`). This file is mostly transformation logic; actual registers live in the 82598/82599 companion files.
