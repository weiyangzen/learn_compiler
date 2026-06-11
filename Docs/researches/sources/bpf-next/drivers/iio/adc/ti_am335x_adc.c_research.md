# Research: sources/bpf-next/drivers/iio/adc/ti_am335x_adc.c

Source group: `group-001937-53209c6620f2`
Grouped report: `Docs/researches/groups/group-001937-53209c6620f2_research.md`

## `sources/bpf-next/drivers/iio/adc/ti_am335x_adc.c`
- Purpose: platform IIO driver for the AM335x/AM437x TSCADC ADC block, supporting direct reads plus hardware-buffered capture via IRQ or cyclic DMA.
- Important symbols/config: `tiadc_device` tracks shared MFD state, selected analog lines, per-channel open/sample delays and averaging, FIFO1 locking, and optional DMA resources; step configuration is central because the ADC shares a sequencer with the touchscreen block.
- Data/control flow: `tiadc_step_config()` programs one sequencer step per enabled channel; direct reads flush FIFO1, arm a one-shot step via `am335x_tsc_se_set_once()`, then poll FIFO1 until a matching step ID appears; buffered mode programs FIFO threshold, enables sequencer cache bits, and either drains FIFO1 in a threaded IRQ or streams via cyclic DMA callbacks.
- Dependencies/integration: tightly coupled to `ti_am335x_tscadc` MFD registers/helpers, IIO kfifo buffer APIs, threaded IRQs, optional DMA engine channel `"fifo1"`, and DT properties like `ti,adc-channels`, `ti,chan-step-avg`, `ti,chan-step-opendelay`, `ti,chan-step-sampledelay`.
- Risks: direct-mode and buffer-mode interaction depends on `fifo1_lock` and on MFD shared-resource helpers behaving correctly; DMA period/threshold sizing assumes the scan size divides the period cleanly; several waits are busy/poll based and rely on hardware eventually reaching idle/FIFO-ready states.
- Study notes: this is the most SoC-integrated file in the set; understanding the sequencer step map and FIFO1 ownership between ADC and touchscreen is essential.
