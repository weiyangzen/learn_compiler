# Research: sources/bpf-next/drivers/iio/adc/bcm_iproc_adc.c

Source group: `group-001930-088e23a9107a`
Grouped report: `Docs/researches/groups/group-001930-088e23a9107a_research.md`

## `sources/bpf-next/drivers/iio/adc/bcm_iproc_adc.c`
Purpose: Broadcom iProc static ADC driver using a syscon/regmap-controlled ADC block shared with touchscreen logic, exposing direct voltage channels via interrupt-driven snapshot conversions.

Important symbols/configuration:
- Register block is split between common controller regs and per-channel regs at `0x800 + channel * 0x20`.
- `struct iproc_adc_priv` tracks syscon `regmap`, ADC clock, mutex, selected channel, last value, and a `completion`.
- `iproc_adc_do_read()` configures one channel in snapshot mode, arms watermark interrupt, waits for completion, and reads one sample.
- Fixed IIO scale is `1800 / 2^10`, returned as `IIO_VAL_FRACTIONAL_LOG2`.

Dependencies and integration:
- Requires `adc-syscon` phandle to obtain shared register space and `tsc_clk`.
- Uses a threaded shared IRQ because the interrupt line is shared with touchscreen logic; `iproc_adc_interrupt_thread()` filters for ADC channel interrupts before waking the thread.
- Direct-mode only; no buffer or trigger integration.

Risks:
- There is an apparent macro typo: `IPROC_ADC_CHANNEL_FULL_INTR_MASK` references `IPROC_ADC_IPROC_ADC_CHANNEL_FULL_INTR`, which is not defined in the visible file. If not fixed elsewhere, this is a compile-time defect.
- Interrupt-mask writes may be unreliable in hardware; the driver includes a retry loop, which signals known hardware flakiness.
- Channel read logic assumes watermark interrupt for one sample and does not appear to drain more than one FIFO entry.
- Shared IRQ plus shared syscon means external users must not reprogram the same block concurrently.

Study notes:
- Read `iproc_adc_enable()` before `iproc_adc_do_read()`; the driver relies on substantial one-time hardware setup.
- The retry-and-dump error path suggests bring-up/debug history is important for this block.
