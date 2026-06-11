# Research: sources/bpf-next/drivers/iio/adc/imx8qxp-adc.c

Source group: `group-001931-56530236ece0`
Grouped report: `Docs/researches/groups/group-001931-56530236ece0_research.md`

## `sources/bpf-next/drivers/iio/adc/imx8qxp-adc.c`
- Purpose: NXP i.MX8QXP ADC driver with runtime PM, FIFO-backed IRQ completion, and per-read reprogramming of trigger/command registers.
- Key symbols/config: `imx8qxp_adc_reg_config()` programs CFG/TCTRL/CMDL/CMDH for a single channel command; `imx8qxp_adc_fifo_config()` sets watermark=1 and enables FIFO watermark interrupts; sample frequency is exposed as `clk_get_rate(adc->clk) / 3`.
- Integration/deps: depends on two clocks (`per`, `ipg`), regulator `"vref"`, runtime PM autosuspend, platform IRQ/MMIO, and OF compatible `"nxp,imx8qxp-adc"`.
- Risks/study notes: `pm_runtime_get_sync()` / `put_sync_autosuspend()` return values are ignored in read/debug paths; FIFO count is read from `FCTRL`, not a dedicated status register, so field interpretation is critical; probe uses non-devm `iio_device_register()` and manual unregister in remove.
