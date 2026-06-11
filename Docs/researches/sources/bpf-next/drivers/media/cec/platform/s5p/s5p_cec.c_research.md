# Research: sources/bpf-next/drivers/media/cec/platform/s5p/s5p_cec.c

Source group: `group-002100-51e890370f96`
Grouped report: `Docs/researches/groups/group-002100-51e890370f96_research.md`

## `sources/bpf-next/drivers/media/cec/platform/s5p/s5p_cec.c`
- Purpose: Samsung S5P CEC platform driver, integrating hardware helpers with the Linux CEC framework and runtime PM.
- Important symbols: `s5p_cec_adap_enable`, `s5p_cec_adap_log_addr`, `s5p_cec_adap_transmit`, threaded IRQ pair, `s5p_cec_probe`, runtime PM ops.
- Dependencies/integration: uses low-level helpers from `exynos_hdmi_cecctrl.c`, syscon PMU phandle, `hdmicec` clock, threaded IRQs, `cec_notifier`, optional DT boolean `needs-hpd` to add `CEC_CAP_NEEDS_HPD`.
- Risks: no explicit locking around `cec->tx`/`cec->rx` state fields between hardirq/thread, relying on IRQ threading discipline. `attempts` is translated to `max(1, attempts - 1)`, so zero retries still becomes one hardware retry. On RX overrun, previous message can be overwritten before worker processes it; code only logs this.
- Study notes: runtime PM gates the clock; `adap_enable(true)` resumes runtime PM and reinitializes hardware each time. TX completion uses `cec_transmit_done` with detailed retry/error counters rather than `cec_transmit_attempt_done`.
