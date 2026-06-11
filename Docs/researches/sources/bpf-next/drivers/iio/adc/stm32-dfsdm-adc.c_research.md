# Research: sources/bpf-next/drivers/iio/adc/stm32-dfsdm-adc.c

Source group: `group-001936-4fbe2c521ed6`
Grouped report: `Docs/researches/groups/group-001936-4fbe2c521ed6_research.md`

## `sources/bpf-next/drivers/iio/adc/stm32-dfsdm-adc.c`
- Purpose: IIO/Audio frontend for STM32 DFSDM filters. It turns DFSDM channels/filters into either an ADC-style IIO device or a PDM audio capture path, with direct reads, buffered DMA, optional hardware triggers, and exported buffer callbacks for ASoC-style consumers.
- Important symbols/configuration: `stm32_dfsdm_adc` is the per-instance state; `stm32_dfsdm_compute_osrs()` derives filter/integrator oversampling and shift parameters; `stm32_dfsdm_start_conv()/stop_conv()` orchestrate channel/filter programming; `stm32_dfsdm_adc_dma_start()` sets cyclic DMA; `stm32_dfsdm_process_data()` strips channel ID bits and rescales samples; DT/fwnode properties include `reg`, `st,filter-order`, `st,filter0-sync`, legacy `st,adc-*` properties, and generic child-node properties like `reg`, `label`, `st,adc-channel-type`, `st,adc-channel-clk-src`.
- Dependencies: built on the shared DFSDM core/header, Linux `regmap`, DMAEngine, IIO core/buffer/trigger APIs, STM32 timer/LPTIM trigger helpers, optional `iio_hw_consumer`, and generic `iio_backend`.
- Integration role: child platform driver matched by `st,stm32-dfsdm-adc` and `st,stm32-dfsdm-dmic`; probe gets the parent DFSDM core via `dev_get_drvdata(dev->parent)`, registers an `iio_dev`, optionally populates audio children, and exports `stm32_dfsdm_get_buff_cb()/release_buff_cb()` for out-of-tree or cross-subsystem consumers.
- Risks: heavy mode matrix means regular/injected/fast/sync/triggered paths are easy to regress; DMA callback bypasses normal IIO trigger semantics for cyclic streaming; `__stm32_dfsdm_read_info_raw()` can enable `hwc` before a later backend-enable failure and return without disabling it; `adc->smask = *scan_mask` assumes a single-word mask; suspend/resume replays only channel config and relies on higher-level buffer re-enable.
- Study notes: the oversampling math is the core of this file; read `stm32_dfsdm_filter_configure()` together with the comment table, then follow `postenable -> dma_start -> start_conv` and the single-shot path `read_raw -> stm32_dfsdm_single_conv`.
