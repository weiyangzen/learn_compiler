# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb_82598.c

Source group: `group-002519-392f030aeeff`
Grouped report: `Docs/researches/groups/group-002519-392f030aeeff_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb_82598.c`
- Purpose: 82598-specific DCB register programming for RX/TX arbiters, PFC, and TC statistics.
- Important symbols/configuration: `ixgbe_dcb_config_rx_arbiter_82598`, `ixgbe_dcb_config_tx_desc_arbiter_82598`, `ixgbe_dcb_config_tx_data_arbiter_82598`, `ixgbe_dcb_config_pfc_82598`, `ixgbe_dcb_hw_config_82598`; register sequences touch `RUPPBMR`, `RMCS`, `RT2CR`, `DPMCS`, `TDTQ2TCCR`, `PDPMCS`, `TDPT2TCCR`, `FCTRL`, `FCRTL/H`, `FCTTV`, `RQSMR`, `TQSMR`.
- Dependencies: arrays computed by generic DCB code (`refill`, `max`, `bwg_id`, `prio_type`, `pfc_en`) and hardware watermarks from `hw->fc`.
- Integration role: backend implementation selected when `hw->mac.type == ixgbe_mac_82598EB`.
- Risks: this code enables/disables arbitration modes by directly rewriting control registers; ordering matters. PFC thresholds come straight from `hw->fc.low_water/high_water` without extra validation here, so callers must prevalidate.
- Study notes: 82598 uses distinct RX/TX arbiter register sets and an older PFC programming model than 82599+. Compare side-by-side with `ixgbe_dcb_82599.c` to understand generation differences.
