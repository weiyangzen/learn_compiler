# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_ptp.c

Source group: `group-002489-2ab8b0182385`
Grouped report: `Docs/researches/groups/group-002489-2ab8b0182385_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_ptp.c`
- Purpose: implements Precision Time Protocol support for i40e hardware, covering PHC timekeeping, Tx/Rx timestamp capture, watchdog recovery for stuck timestamp latches, hardware timestamp configuration, external pin/1PPS control, and reset-time clock preservation.
- Important symbols: increment constants such as `I40E_PTP_40GB_INCVAL` and per-link multipliers drive `i40e_ptp_set_increment()`; `i40e_ptp_read()` / `i40e_ptp_write()` access `PRTTSYN_TIME_{L,H}`; `i40e_ptp_adjfine()` and `i40e_ptp_adjtime()` implement `ptp_clock_info` ops; `i40e_ptp_set_timestamp_mode()` translates `kernel_hwtstamp_config` into `PRTTSYN_CTL*` programming; pin handling is modeled by `enum i40e_ptp_gpio_pin_state`, `struct i40e_ptp_pins_settings`, and the `i40e_ptp_pin_led_allowed_states[]` table.
- Dependencies: depends on Linux PTP core (`ptp_clock_info`, `ptp_clock_register`, `ptp_clock_event`), kernel time helpers (`timespec64`, `ktime_get`, `ns_to_ktime`), driver core types (`struct i40e_pf`, `struct i40e_hw`), MMIO helpers, and AQ link queries via `i40e_aq_get_link_info()`.
- Integration role: this file is the adapter between Linux’s PTP/hwtstamp user APIs and the device registers. It also plugs into the driver’s service/reset paths via `i40e_ptp_rx_hang()`, `i40e_ptp_tx_hang()`, `i40e_ptp_save_hw_time()`, `i40e_ptp_restore_hw_time()`, `i40e_ptp_init()`, and `i40e_ptp_stop()`.
- Risks: support is tightly conditioned on PF ownership and device ID/subsystem ID; at 100Mb/s the code warns and programs a zero multiplier, effectively disabling useful PHC progression; `i40e_aq_get_link_info()` return status is ignored in `i40e_ptp_set_increment()`; non-PF0 pin requests often succeed as no-ops for userspace compatibility, which can hide misrouting; `i40e_ptp_init()` calls `i40e_ptp_set_1pps_signal_hw()` even if clock registration failed.
- Study notes: the main design simplification is that hardware exposes full 64-bit nanoseconds, so there is no cyclecounter/timecounter layer here. The most device-specific logic is the pin/LED admissibility matrix and the latch cleanup logic around `PRTTSYN_STAT_1` and `RXTIME` registers.
