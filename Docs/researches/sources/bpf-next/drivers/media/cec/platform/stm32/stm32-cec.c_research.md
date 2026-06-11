# Research: sources/bpf-next/drivers/media/cec/platform/stm32/stm32-cec.c

Source group: `group-002100-51e890370f96`
Grouped report: `Docs/researches/groups/group-002100-51e890370f96_research.md`

## `sources/bpf-next/drivers/media/cec/platform/stm32/stm32-cec.c`
- Purpose: STM32 CEC driver using regmap-backed MMIO, two clocks, optional reset handle storage, and a byte-stream TX/RX interrupt state machine.
- Important symbols: `stm32_cec`, `cec_hw_init`, `stm32_tx_done`, `stm32_rx_done`, `stm32_cec_adap_enable/log_addr/transmit`, `stm32_cec_regmap_cfg`.
- Dependencies/integration: platform MMIO -> `devm_regmap_init_mmio_clk`, `cec` and `hdmi-cec` clocks, threaded IRQs, CEC core. Advertises `CEC_CAP_PHYS_ADDR | CEC_MODE_MONITOR_ALL`.
- Risks: `clk_enable(cec->clk_hdmi_cec)` return value is ignored in `adap_enable(true)`. `regmap_read_poll_timeout()` result in `adap_log_addr()` is ignored, so timeout would not abort address reprogramming. `rx_msg.len` increments on every `RXBR` with no explicit visible bound check before write into `msg[]`.
- Study notes: TX is FIFO-like: start with header, then feed bytes on `TXBR`, set `TXEOM` when final byte is about to be sent. The comment notes `CEC_CAP_PHYS_ADDR` should disappear when notifier-based EDID integration exists.
