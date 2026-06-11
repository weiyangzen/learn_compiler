# Research: sources/bpf-next/drivers/media/cec/platform/tegra/tegra_cec.c

Source group: `group-002100-51e890370f96`
Grouped report: `Docs/researches/groups/group-002100-51e890370f96_research.md`

## `sources/bpf-next/drivers/media/cec/platform/tegra/tegra_cec.c`
- Purpose: NVIDIA Tegra HDMI CEC platform driver using explicit register programming, software-fed TX FIFO, RX byte collection, and notifier hookup to HDMI.
- Important symbols: `tegra_cec`, `tegra_cec_error_recovery`, IRQ pair, `tegra_cec_adap_enable`, `tegra_cec_adap_log_addr`, `tegra_cec_adap_monitor_all_enable`, `tegra_cec_adap_transmit`, probe/remove, PM suspend/resume.
- Dependencies/integration: platform MMIO, `cec` clock, notifier HDMI phandle, Tegra-specific register ABI from `tegra_cec.h`, threaded IRQs.
- Risks: TX completion/status fields and RX flags are plain booleans/ints shared between IRQ and thread without explicit locking. Probe uses manual `platform_get_resource` + `devm_request_mem_region` + `devm_ioremap` instead of simpler helpers. `attempts` is ignored; only retry/new-frame behavior is encoded from `signal_free_time_ms`.
- Study notes: transmission is staged by enabling `TX_REGISTER_EMPTY` interrupt and pushing words one by one. Error recovery hard-resets HW control and clears interrupts before resuming.
