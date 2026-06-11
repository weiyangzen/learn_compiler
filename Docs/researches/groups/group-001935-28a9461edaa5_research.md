## `sources/bpf-next/drivers/iio/adc/rohm-bd79124.c`
- Purpose: IIO + GPIO driver for ROHM BD79124, exposing up to 8 ADC channels, threshold events, and unused pins as GPOs over I2C/regmap.
- Important symbols/config: `bd79124_data` caches threshold state, suppression state, GPIO validity mask, and conversion mutex. `bd79124_regmap` uses 16-bit register addresses with device-specific multi-read/write flags. Channel/limit packing is handled by `bd79124_raw`, `BD79124_RAW_TO_INT`, and `bd79124_{read,write}_reg_to_int()`.
- Dependencies/integration: built on `regmap`, IIO event ABI, threaded IRQs, regulators (`vdd`, `iovdd`), and gpiolib. Probe uses `devm_iio_adc_device_alloc_chaninfo_se()` so DT child channels decide which pins are ADCs vs GPOs.
- Risks: `bd79124_enable_event()` appears to use `alarm_f_limit` for both rising and falling cases, so rising re-enable/programming likely writes the wrong cached limit. Event handling depends on rate-limiting by temporarily widening thresholds; stale cache or failed restore can silently suppress alerts.
- Study notes: measurement control is sequencer-centric: raw reads temporarily replace `AUTO_CHANNELS`, perform a one-channel conversion, then restore the prior background monitoring set.

## `sources/bpf-next/drivers/iio/adc/rtq6056.c`
- Purpose: Richtek RTQ6056/RTQ6059 power-monitor ADC driver providing shunt voltage, bus voltage, power, and current channels, plus triggered-buffer support.
- Important symbols/config: `richtek_dev_data` abstracts chip differences: register fields, scales, conversion defaults, averaging tables, and callbacks. `rtq6056_channels` vs `rtq6059_channels` differ mainly in advertised per-channel capabilities; runtime behavior is selected through `device_get_match_data()`.
- Dependencies/integration: uses I2C SMBus word access via big-endian regmap, runtime PM autosuspend, device properties (`shunt-resistor-micro-ohms`), regmap fields for bitfield writes, and IIO triggered buffers.
- Risks: `rtq6059_adc_set_average()` ignores failure from the second `regmap_field_write()` and still returns success. Sampling-frequency writes are rejected for RTQ6059 through `fixed_samp_freq`, so user-visible ABI differs subtly by compatible.
- Study notes: current scaling is indirect: current raw values depend on calibration register programming via the shunt resistor sysfs attribute, while voltage/power scales come from chip-specific `read_scale()` callbacks.

## `sources/bpf-next/drivers/iio/adc/rzg2l_adc.c`
- Purpose: Renesas RZ/G2L/RZ/G3S platform ADC driver for direct single-conversion reads with interrupt completion and runtime PM.
- Important symbols/config: `rzg2l_adc_hw_params` captures SoC-specific masks, sampling defaults, interrupt width, channel count, and optional `ADIVC` divider support. `rzg2l_adc_parse_properties()` builds the channel table from DT child nodes using the generic IIO ADC helper.
- Dependencies/integration: MMIO + platform IRQ + reset controls (`adrst-n`, `presetn`) + runtime PM. Conversion path is serialized with `adc->lock`, programs a one-hot channel mask into `ADM2`, waits on `completion`, then reads `ADCR(n)`.
- Risks: direct-read only; no scale/offset ABI is exported, so consumers get raw codes only. `RZG2L_ADC_TIMEOUT` is derived from `usecs_to_jiffies(4)`, so effective timeout granularity depends on kernel tick resolution and is easy to misread as a strict 4 us bound.
- Study notes: channel type is data-driven from `rzg2l_adc_channels[]`; channel 8 on RZ/G3S is `IIO_TEMP`, which changes only the exported label/type, not the raw conversion path.

## `sources/bpf-next/drivers/iio/adc/rzn1-adc.c`
- Purpose: Renesas RZ/N1 ADC controller driver that can expose ADC1 channels, ADC2 channels, or both, depending on which regulator pairs are described/enabled in DT.
- Important symbols/config: three static channel tables model ADC1-only, ADC2-only, and mixed-core cases; mixed mode switches scale from shared-by-type to per-channel because Vref may differ between cores. `rzn1_adc_core_get_regulators()` uses optional regulator presence as the feature gate for each ADC core.
- Dependencies/integration: MMIO platform driver with enabled `pclk` and `adc` clocks, runtime PM, regulators `adc{1,2}-avdd` and `adc{1,2}-vref`, and IIO direct mode.
- Risks: `rzn1_adc_read_raw_ch()` assigns `ret = IIO_VAL_INT` but returns `0`, so successful raw conversions likely report the wrong IIO return code. Channel numbering is logical 0..15, while hardware VC routing allows future cross-core pairings not yet represented in IIO channels.
- Study notes: conversion uses VC slots as transient routing state: one IIO channel maps to one VC programmed on demand, not to a permanently assigned hardware sequence entry.

## `sources/bpf-next/drivers/iio/adc/rzt2h_adc.c`
- Purpose: Renesas RZ/T2H / RZ/N2H ADC direct-read driver with per-resume calibration.
- Important symbols/config: `rzt2h_adc_read_single()` selects exactly one bit in `ADANSA0`, starts a single conversion via `ADCSR`, waits for IRQ completion, then reads `ADDR(ch)`. Scale is fixed to `1800 / 2^12`.
- Dependencies/integration: platform MMIO, named IRQ `"adi"`, runtime PM autosuspend, and calibration via `ADCALCTL` during runtime resume.
- Risks: `max_channels` is computed in `rzt2h_adc_parse_properties()` but never used for validation or hardware programming. Calibration runs on every runtime resume, which is simple but may add latency and assumes the hardware tolerates repeated recalibration.
- Study notes: channel discovery again relies on `devm_iio_adc_device_alloc_chaninfo_se()`, so DT child selection determines the exported subset out of 16 possible channels.

## `sources/bpf-next/drivers/iio/adc/sc27xx_adc.c`
- Purpose: Spreadtrum/Unisoc SC27xx PMIC ADC driver with per-variant scaling/calibration, raw reads, processed voltage reads, and writable scale selection.
- Important symbols/config: `sc27xx_adc_variant_data` captures PMIC-specific register layout, calibration graphs, default scale initialization, ratio mapping, and whether channel 30/31 require switching Vref to 3.5 V. Conversion math uses NVMEM calibration cells plus channel/scale-specific ratios.
- Dependencies/integration: parent regmap from the PMIC MFD, hardware spinlock for shared ADC arbitration, optional `vref` regulator, NVMEM cells `big_scale_calib`/`small_scale_calib`, and IIO direct mode.
- Risks: `big_scale_graph` and `small_scale_graph` are global mutable calibration state, so multiple devices/variants would share calibrated graphs rather than keeping per-device copies. `write_raw(IIO_CHAN_INFO_SCALE)` blindly updates `channel_scale[]` without validating that the requested scale is legal for the variant/channel.
- Study notes: processed values are not a simple `scale * raw`; they route through a calibrated piecewise-linear graph, then channel-specific attenuation ratios. Channel 20 intentionally exposes raw only.

## `sources/bpf-next/drivers/iio/adc/sd_adc_modulator.c`
- Purpose: minimal sigma-delta modulator driver that supports both legacy IIO-device registration and the newer IIO-backend registration path.
- Important symbols/config: backend mode is enabled by presence of `#io-backend-cells`; backend ops only implement enable/disable and scale/offset reads. Legacy mode registers a single 1-bit voltage channel with `INDIO_BUFFER_HARDWARE`.
- Dependencies/integration: optional `vref` regulator, IIO backend framework (`struct iio_backend_info`), and standard platform DT matching on `"sd-modulator"` / `"ads1201"`.
- Risks: the legacy path references `iio_sd_mod_iio_info`, which is only forward-declared in this file; its definition is not visible in the provided snippet, so this unit depends on an out-of-scope symbol resolution path. Backend mode reports only `vref_mv` scale and zero offset; no raw read path exists here.
- Study notes: the file is mostly an adapter layer; real sampling/bitstream handling is expected elsewhere in the IIO backend consumer path.

## `sources/bpf-next/drivers/iio/adc/sophgo-cv1800b-adc.c`
- Purpose: Sophgo CV1800B SAR ADC driver for 3 direct-read voltage channels, with either interrupt-driven or polling completion.
- Important symbols/config: `CV1800B_ADC_CYC_SET_REG` encodes startup/sample/clock-div/compare cycles, and probe programs a fixed default (`15/15/1/15`). `cv1800b_adc_wait()` falls back to busy polling when no IRQ is available.
- Dependencies/integration: platform MMIO, optional IRQ, enabled clock, completion + mutex for serialized conversions, and IIO direct mode.
- Risks: sample-frequency reporting is derived from cycle register contents and clock rate, but there is no writable ABI to change those timings. IRQ mode only initializes `completion` when `irq > 0`; `irq == 0` follows the polling path, so correctness depends on the platform IRQ API convention.
- Study notes: each measurement hard-resets `ADC_CTRL` to 0 before selecting a channel and enabling the ADC, so the driver treats the controller as strictly one-shot.

## `sources/bpf-next/drivers/iio/adc/spear_adc.c`
- Purpose: ST SPEAr ADC driver covering SPEAr600 and earlier SPEAr3xx layout differences for single-shot voltage reads.
- Important symbols/config: dual register-layout structs (`adc_regs_spear3xx` and `adc_regs_spear6xx`) are accessed through helper wrappers to hide offset differences. `spear_adc_set_clk()` derives low/high clock phases from APB clock and requested sampling frequency.
- Dependencies/integration: platform MMIO, IRQ completion, enabled clock, DT properties `sampling-frequency`, optional `average-samples`, and optional `vref-external`.
- Risks: raw reads wait on `completion` with no timeout, so a lost interrupt can block indefinitely. `spear_adc_write_raw()` only validates frequency range, not whether the resulting divider gives an exact or hardware-optimal clock.
- Study notes: the conversion command is packed entirely into the status register: channel number, averaging, vref source, enable, and start bit are all written at once.

## `sources/bpf-next/drivers/iio/adc/stm32-adc-core.c`
- Purpose: shared STM32 ADC block/core driver that manages common clocks, regulators, analog-switch supply routing, shared IRQ fanout, runtime PM, and child ADC instance population.
- Important symbols/config: `stm32_adc_priv_cfg` parameterizes family differences: common register map, clock-selection routine, max clock, optional IP identification, syscfg capabilities, IRQ topology, and max ADC count. `stm32_adc_irq_probe()` creates an IRQ domain so per-instance drivers receive logical interrupts from shared/common IRQ lines.
- Dependencies/integration: child instance driver is `stm32-adc.c`; this file provides `struct stm32_adc_common` through platform child population. Also depends on regulators (`vdda`, `vref`, optional `vdd`, `booster`), optional syscfg regmap, clocks `adc`/`bus`, and runtime PM.
- Risks: clock selection is heavily SoC-specific and sensitive to duty-cycle constraints; wrong clock tree data can reject otherwise present hardware. Supply-switch logic for low-VDDA cases combines syscfg state with regulator state, so suspend/resume correctness depends on those external components behaving consistently.
- Study notes: the most important abstraction boundary is that common hardware state lives here, while per-instance sequencing/conversion logic is delegated to child devices created by `of_platform_populate()`.

## `sources/bpf-next/drivers/iio/adc/stm32-adc-core.h`
- Purpose: register/bitfield ABI header shared by STM32 ADC core and instance drivers.
- Important symbols/config: defines per-family register offsets (`STM32F4_*`, `STM32H7_*`, `STM32MP1_*`, `STM32MP13_*`), common constants like `STM32_ADC_MAX_ADCS`, and `struct stm32_adc_common` carrying shared MMIO base, physical base, analog clock rate, reference voltage, and common spinlock.
- Dependencies/integration: included by both `stm32-adc-core.c` and `stm32-adc.c`; this header is the contract that keeps family-specific register programming synchronized across the split driver architecture.
- Risks: many masks/shifts are reused across families with slight semantic differences, so misuse of the wrong `regspec` against a family would silently program bad fields. The header intentionally encodes hardware knowledge but no validation logic.
- Study notes: reading this header first helps decode the later `regspec` tables in `stm32-adc.c`; the tables are mostly structured projections of these constants.

## `sources/bpf-next/drivers/iio/adc/stm32-adc.c`
- Purpose: per-instance STM32 ADC IIO driver handling channel description, scan sequencing, single-shot reads, buffered capture, DMA/PIO data paths, trigger routing, differential channels, oversampling, and calibration-aware prepare/unprepare flows.
- Important symbols/config: `stm32_adc_cfg` is the per-family strategy table; `stm32_adc_regspec` maps generic operations onto family registers/bitfields. Channel parsing supports both legacy flat properties and child-node based descriptions, including differential pairs and internal channels (`vrefint`, `vbat`, `vddcore`, etc.).
- Dependencies/integration: relies on `stm32_adc_common` from the core driver, IIO triggered buffers, optional DMA `"rx"`, runtime PM, nvmem cell `"vrefint"`, STM32 timer/lptimer triggers, and family-specific calibration/power-up paths. Probe obtains its logical IRQ from the core-driver-created IRQ domain.
- Risks: processed `vrefint` reads compute `3300 * cal / raw`, so only the internal-reference channel meaningfully supports `IIO_CHAN_INFO_PROCESSED`; other processed reads are rejected. The H7/MP1 calibration path is complex and stateful; failures during save/restore of linear calibration factors can leave the ADC enabled but incorrectly calibrated.
- Study notes: there are effectively two data planes: PIO/IRQ for single conversions and no-DMA triggered buffering, and cyclic DMA for high-rate buffered scans. The code is table-driven enough that understanding `stm32_adc_cfg` + `stm32_adc_regspec` is the key to understanding family differences.
