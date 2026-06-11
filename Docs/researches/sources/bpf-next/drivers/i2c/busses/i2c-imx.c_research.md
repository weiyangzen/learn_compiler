# Research: sources/bpf-next/drivers/i2c/busses/i2c-imx.c

Source group: `group-001910-22f521b83b77`
Grouped report: `Docs/researches/groups/group-001910-22f521b83b77_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-imx.c`
- Purpose: full-featured Linux I2C adapter driver for Freescale/NXP i.MX-family controllers, covering multiple SoC variants, master transfers, optional target/slave mode, DMA, runtime PM, ACPI/OF matching, and bus recovery.
- Important symbols/config: `struct imx_i2c_struct` is the central per-controller state; `struct imx_i2c_hwdata` abstracts SoC differences (`regshift`, divider tables, IRQ-clear semantics, enable semantics, erratum `has_err007805`); transfer paths split across PIO/IRQ state machine (`enum imx_i2c_state`), atomic polling, and DMA (`DMA_THRESHOLD`, `DMA_TIMEOUT`).
- Dependencies/integration: hooks into `i2c_algorithm`, `pm_runtime`, `clk` notifier, DT/ACPI/platform IDs, optional DMA engine channels `"tx"`/`"rx"`, optional pinctrl-backed bus recovery, and Linux I2C slave event callbacks.
- Risks/study notes: a lot of behavior is SoC-semantic-sensitive (`W0C` vs `W1C`, inverted enable bit on VF610); master/slave sharing is lock/timer-driven and subtle; timeout/restart ordering around STOP generation is hardware-specific; in `i2c_imx_xfer_common()` the block-read check uses `msgs->flags` instead of `msgs[i].flags`, worth verifying as a possible current-message bug.
