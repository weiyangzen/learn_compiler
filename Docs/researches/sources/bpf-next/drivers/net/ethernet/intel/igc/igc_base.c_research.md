# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc_base.c

Source group: `group-002515-f4fa8c11772b`
Grouped report: `Docs/researches/groups/group-002515-f4fa8c11772b_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_base.c`
- Purpose: base hardware support for I225/I226-class devices: reset, invariant discovery, NVM sizing, PHY initialization, base MAC/PHY op tables, initial hardware setup, and FIFO/PHY power-management helpers.
- Important symbols/config: `igc_reset_hw_base()`, `igc_init_nvm_params_base()`, `igc_setup_copper_link_base()`, `igc_init_{mac,phy}_params_base()`, `igc_get_invariants_base()`, `igc_init_hw_base()`, `igc_rx_fifo_flush_base()`, and device ID classifiers `igc_is_device_id_i225/i226()`.
- Dependencies/integration role: uses lower-level helpers from `igc_i225.h`, `igc_mac.h`, and `igc_hw.h`; exports `igc_base_info` containing base MAC/PHY operations for later per-device specialization.
- Risks/study notes: reset flow intentionally tolerates auto-read timeout to allow blank/EEPROM-less devices to continue; PHY init forcibly resets before reading ID to recover from firmware leaving page select wrong; RX FIFO flush contains a manageability-specific workaround that temporarily disables all RX queues.
