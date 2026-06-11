# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb_82599.c

Source group: `group-002519-392f030aeeff`
Grouped report: `Docs/researches/groups/group-002519-392f030aeeff_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_dcb_82599.c`
- Purpose: 82599/X540/X550-family DCB backend, including RX/TX arbiter programming, PFC setup, and TC statistics mapping.
- Important symbols/configuration: `ixgbe_dcb_config_rx_arbiter_82599`, `ixgbe_dcb_config_tx_desc_arbiter_82599`, `ixgbe_dcb_config_tx_data_arbiter_82599`, `ixgbe_dcb_config_pfc_82599`, `ixgbe_dcb_hw_config_82599`; explicit UP-to-TC programming via `RTRUP2TC`/`RTTUP2TC`; PFC uses `FCCFG`, `MFLCN`, `FCRTL_82599`, `FCRTH_82599`.
- Dependencies: generic DCB-computed arrays and `prio_tc` mapping; `hw->mac.type` branches slightly inside PFC logic for X540/X550 per-TC receive PFC support.
- Integration role: the main DCB backend for newer ixgbe MACs, selected by `ixgbe_dcb.c` and also used by DCB netlink workflows.
- Risks: queue statistics mapping is hard-coded to the hardware’s non-uniform TX queue distribution; if queue topology changes elsewhere, stats assumptions here would become stale. PFC enablement derives TC thresholds by scanning priority-to-TC assignments, so wrong `prio_tc` mappings can silently shift which TCs get lossless behavior.
- Study notes: this is the more feature-complete DCB backend. The split between descriptor-plane arbitration, packet-plane arbitration, and PFC thresholding is central to understanding how DCB is realized on newer hardware.
