# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc_ptp.c

Source group: `group-002518-4dada6fe5775`
Grouped report: `Docs/researches/groups/group-002518-4dada6fe5775_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_ptp.c`
- Purpose: I225 PTP/PHC support for Intel `igc`, including clock read/write/adjust, hardware RX/TX timestamping, external timestamp and periodic output pins, PCIe PTM-based cross-timestamping, and suspend/reset handling.
- Important symbols: `igc_ptp_read`, `igc_ptp_adjfine_i225`, `igc_ptp_adjtime_i225`, `igc_ptp_gettimex64_i225`, `igc_ptp_feature_enable_i225`, `igc_ptp_set_timestamp_mode`, `igc_ptp_tx_hwtstamp`, `igc_ptp_init`, `igc_ptp_reset`. `adapter->ptp_caps` is populated with PHC callbacks; `adapter->tx_tstamp[]` models four TX timestamp registers.
- Configuration/register use: programs `IGC_SYSTIM*`, `IGC_TIMINCA`, `IGC_TIMADJ`, `IGC_TSAUXC`, `IGC_TSIM`, `IGC_TSYNCRXCTL`, `IGC_TSYNCTXCTL`, `IGC_TSSDP`, trigger/frequency output registers, and PTM registers `IGC_PTM_*`. Locking is split across `tmreg_lock`, `ptp_tx_lock`, `free_timer_lock`, and `ptm_lock`.
- Dependencies: Linux PTP core (`ptp_clock_info`, `ptp_clock_register`, `get_device_system_crosststamp`), kernel time APIs, PCI PTM helpers, SKB/XDP timestamp delivery (`skb_tstamp_tx`, `xsk_tx_metadata_complete`), and register macros from `igc_regs.h`.
- Integration role: bridges hardware timers and timestamp registers into netdev timestamping, socket/XDP completion paths, interrupt paths (`igc_ptp_tx_tstamp_event`), and device lifecycle (`init/suspend/stop/reset`).
- Risks: multiple hardware-specific workarounds imply fragile behavior, especially TX timestamp register 0 race handling and PTM polling; timeout/cleanup paths must correctly release SKB/XSK state; several paths assume `igc_i225` only.
- Study notes: the clearest entry points are `igc_ptp_init`, `igc_ptp_set_timestamp_mode`, `igc_ptp_tx_hwtstamp`, and `igc_ptp_reset`; follow how `adapter->tstamp_config`, `adapter->perout[]`, and `adapter->tx_tstamp[]` carry state across resets and interrupts.
