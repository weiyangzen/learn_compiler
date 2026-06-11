# Research: sources/bpf-next/drivers/input/touchscreen/fsl-imx25-tcq.c

Source group: `group-002033-ddc1debfa24d`
Grouped report: `Docs/researches/groups/group-002033-ddc1debfa24d_research.md`

## `sources/bpf-next/drivers/input/touchscreen/fsl-imx25-tcq.c`
- Purpose: platform driver for the i.MX25 TCQ touchscreen conversion queue hardware attached to the ADC, implementing 4-wire resistive sampling in hardware-assisted sequences.
- Important symbols: `imx25_setup_queue_cfgs()` programs precharge/touch-detect/X/Y measurement queue entries; `mx25_tcq_irq()` handles pen-down/FIFO-ready/error conditions; `mx25_tcq_create_event_for_4wire()` averages queued samples and validates pre/post touch threshold.
- Configuration/dependencies: depends on parent `mx25_tsadc` MFD state (`regs`, `clk`), regmap over MMIO, OF properties `fsl,wires`, optional `fsl,pen-threshold`, `fsl,settling-time-ns`, `fsl,pen-debounce-ns`; only 4-wire mode is supported.
- Integration role: input open enables the ADC clock, initializes queue hardware, and re-enables touch detection; threaded IRQ drains FIFO samples and emits `ABS_X/ABS_Y/BTN_TOUCH`.
- Risks/study notes: `sample_count` defaults to 3 and is not DT-configurable in visible code; recovery from FIFO over/underrun resets back to touch detection rather than trying to salvage queued data.
