# Research: sources/bpf-next/drivers/media/cec/platform/sti/stih-cec.c

Source group: `group-002100-51e890370f96`
Grouped report: `Docs/researches/groups/group-002100-51e890370f96_research.md`

## `sources/bpf-next/drivers/media/cec/platform/sti/stih-cec.c`
- Purpose: STMicroelectronics STIH4xx HDMI CEC platform driver with direct MMIO register programming and threaded IRQ completion.
- Important symbols: `stih_cec`, `stih_cec_adap_enable`, `stih_cec_adap_log_addr`, `stih_cec_adap_transmit`, `stih_tx_done`, `stih_rx_done`, probe/remove.
- Dependencies/integration: `cec_notifier_parse_hdmi_phandle`, `cec_adapter`, `cec-clk`, platform MMIO/IRQ. Driver enables array-based TX/RX mode and programs timing thresholds from clock rate.
- Risks: `signal_free_time` and `attempts` arguments are ignored in transmit path. `stih_cec_adap_log_addr()` does `1 << logical_addr` before checking `CEC_LOG_ADDR_INVALID`, so invalid address handling relies on subsequent reset; shift width should be reviewed. RX errors just return without explicit buffer reset logic in visible code.
- Study notes: hardware adds start/end of message bits automatically. Status is latched in hardirq and processed later from `cec->irq_status`.
