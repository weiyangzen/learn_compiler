## `sources/bpf-next/drivers/iio/adc/mp2629_adc.c`
- Purpose: simple IIO ADC frontend for the MP2629 charger PMIC, exposing five one-shot/direct channels backed by the parent MFD regmap.
- Important symbols/config: `MP2629_ADC_CHAN()` and `mp2629_channels[]` define `BATT_VOLT`, `SYSTEM_VOLT`, `INPUT_VOLT`, `BATT_CURRENT`, `INPUT_CURRENT`; `mp2629_read_raw()` returns raw register values plus fixed per-channel scale; probe enables ADC via `MP2629_REG_ADC_CTRL` bits `MP2629_ADC_START` and `MP2629_ADC_CONTINUOUS`.
- Dependencies: Linux IIO core, `regmap`, platform driver model, and parent `struct mp2629_data` from `<linux/mfd/mp2629.h>`; uses IIO consumer mapping through `mp2629_adc_maps[]`.
- Integration role: child platform device under the MP2629 MFD; registers an IIO device named `"mp2629-adc"` and publishes named maps for `"mp2629_charger"` consumers.
- Risks/study notes: only `INPUT_VOLT` masks off bit 7 in raw reads, implying mixed register layout; cleanup disables `CONTINUOUS` then `START`, but probe failure path clears them in two separate writes as well; no buffered mode, no locking, and scales are hardcoded from datasheet assumptions.

## `sources/bpf-next/drivers/iio/adc/mt6359-auxadc.c`
- Purpose: shared MediaTek PMIC AUXADC driver covering MT6357/58/59/6363/6373 variants, including standard ADC reads and special battery impedance paths.
- Important symbols/config: `struct mtk_pmic_auxadc_info` is the per-chip descriptor hub; `MTK_PMIC_IIO_CHAN`, `*_channels[]`, `*_ch_desc[]`, and `*_regs[]` encode channel metadata, request/readiness routing, resistor ratios, external GPIO muxing, and register layouts; `mt6359_auxadc_read_raw()` handles `RAW` and `SCALE`, dispatching VBAT/IBAT to chip-specific `read_imp()`.
- Dependencies: IIO core, `regmap`, device match data, MediaTek MFD/core regmap plumbing, dt-bindings channel enums, and `scoped_guard()` / cleanup helpers from newer kernel infrastructure.
- Integration role: platform child of a PMIC MFD; abstracts both PWRAP and SPMI access (`is_spmi`) and normalizes multiple PMIC generations behind one IIO driver and one OF match table.
- Risks/study notes: this file is heavily table-driven, so correctness depends on `scan_index` alignment between IIO channel arrays and `desc[]`; timeout handling is stateful (`timed_out`) and triggers full AUXADC reset on repeated failures; SPMI reads require special high-byte readiness polling; MT6363/6373 external VIN channels reuse a shared ADC result register with runtime GPIO/pullup selection, so sequencing bugs would corrupt readings.

## `sources/bpf-next/drivers/iio/adc/mt6360-adc.c`
- Purpose: IIO ADC driver for MT6360 exposing direct reads plus triggered-buffer capture for multiple charger/PMU telemetry channels.
- Important symbols/config: `mt6360_adc_read_channel()` serializes conversions with `adc_lock`, programs preferred channel, waits based on `last_off_timestamps[]`, then polls `MT6360_REG_PMUADCRPT1`; `mt6360_adc_read_scale()` and `mt6360_adc_read_offset()` provide channel-specific conversions, including dynamic IBUS scaling from `MT6360_REG_PMUCHGCTRL3`; `mt6360_adc_trigger_handler()` batch-reads active channels into the IIO buffer.
- Dependencies: `regmap`, ktime/delay APIs, IIO triggered-buffer support, parent regmap from the PMIC/MFD.
- Integration role: platform child using parent regmap; supports both sysfs direct mode and buffered triggered acquisition with a soft timestamp channel.
- Risks/study notes: comments document background hardware consumers for `VBAT` and `TS`, which is why the driver validates report-channel identity instead of trusting first completion; the driver always rewrites `PMUADCCFG` and preferred-channel state on exit, so concurrent external users could still interfere if they bypass this driver; scale units are encoded as IIO return types, so readers should verify userspace interpretation rather than assuming SI units from names alone.

## `sources/bpf-next/drivers/iio/adc/mt6370-adc.c`
- Purpose: MT6370/RT5081-family charger ADC driver providing raw, scale, and temperature offset data through IIO.
- Important symbols/config: `mt6370_adc_read_channel()` starts conversion by writing `MT6370_REG_CHG_ADC`, polls for `MT6370_ADC_START_MASK` clear, then reads big-endian result from `MT6370_REG_ADC_DATA_H`; scale selection depends on channel plus runtime charger settings in `CHG_CTRL3`/`CHG_CTRL7`; vendor ID from `MT6370_REG_DEV_INFO` selects IBUS/IBAT scaling variants.
- Dependencies: `regmap`, IIO core, dt-binding channel IDs from `mediatek,mt6370_adc.h`, parent platform regmap.
- Integration role: lightweight platform IIO device on top of a charger/MFD parent, exposing nine channels with stable labels.
- Risks/study notes: `mt6370_adc_read_offset()` ignores `chan` and always returns `-20`, but only `TEMP_JC` advertises offset support, so correctness relies on channel metadata; ADC accesses are serialized by `adc_lock`; scale math mixes integer and fractional returns, so channel consumers need per-channel interpretation.

## `sources/bpf-next/drivers/iio/adc/mt6577_auxadc.c`
- Purpose: MediaTek SoC AUXADC MMIO driver for up to 16 voltage channels, with per-SoC quirks for calibration and global-idle polling.
- Important symbols/config: `struct mtk_auxadc_compatible` controls `sample_data_cali` and `check_global_idle`; `mt6577_auxadc_read()` drives the hardware sequence by clearing stale ready state, triggering sample, optionally polling global idle, then waiting for per-channel ready and returning 12-bit raw data; `mt6577_auxadc_read_raw()` converts sampled data to millivolts using `VOLTAGE_FULL_RANGE / AUXADC_PRECISE`.
- Dependencies: MMIO (`readl/writel`), polling helpers, clock framework, platform resources, simple PM ops.
- Integration role: SoC ADC block driver, not PMIC child; tied to device-tree compatibles such as `mt8173-auxadc`, `mt8186-auxadc`, `mt6765-auxadc`.
- Risks/study notes: `mt_auxadc_get_cali_data()` is a stub returning raw data unchanged despite a compatibility flag suggesting calibration support; clock enable/disable is split across probe, suspend/resume, and cleanup, so power sequencing matters; only processed values are exposed, not raw counts.

## `sources/bpf-next/drivers/iio/adc/mxs-lradc-adc.c`
- Purpose: Freescale MXS LRADC driver supporting direct reads, triggered buffered capture, runtime scale switching via divide-by-two, and synthesized die temperature.
- Important symbols/config: `mxs_lradc_adc_read_single()` maps a requested channel onto virtual slot 0 and waits on IRQ/completion; `mxs_lradc_adc_read_temp()` derives temperature from channel 9 minus channel 8; `scale_avail[][]`, `is_divided`, and `write_raw()` implement selectable input range; trigger/buffer logic uses LRADC delay channel 0 and per-scan channel remapping.
- Dependencies: MXS LRADC MFD core (`struct mxs_lradc`), IRQs from parent device tree, IIO trigger/buffer APIs, STMP reset/helper macros.
- Integration role: ADC child driver layered on the broader MXS LRADC block, sharing channels with touchscreen/touchbutton functions and therefore validating scan masks against reserved hardware uses.
- Risks/study notes: raw and buffered modes are mutually exclusive by design (`iio_device_claim_direct()`); buffer setup is sensitive to channel remapping slots and reserved-channel accounting; scale sysfs availability is emitted per channel using custom attributes rather than generic IIO availability helpers.

## `sources/bpf-next/drivers/iio/adc/nau7802.c`
- Purpose: I2C driver for the NAU7802 24-bit two-channel ADC, exposing channel selection, gain, and sample-rate control via IIO.
- Important symbols/config: `nau7802_read_raw()` switches `CTRL2.CHS` when needed and then reads either via IRQ (`nau7802_read_irq()`) or polling (`nau7802_read_poll()`); `NAU7802_MIN_CONVERSIONS` enforces settling after channel/gain/rate changes; `scale_avail[]` is precomputed from `vref_mv` and gain index, and `write_raw()` maps requested scale to `CTRL1` gain or sample frequency to `CTRL2.CRS`.
- Dependencies: SMBus byte accesses over I2C, optional IRQ line, IIO sysfs attributes, firmware property `"nuvoton,vldo"`.
- Integration role: standalone precision ADC with two IIO voltage channels and configurable acquisition behavior.
- Risks/study notes: the driver assumes continuous conversions and uses IRQ enable/disable only as a notification mechanism; sample-frequency availability sysfs lists `"10 40 80 320"` even though `nau7802_sample_freq_avail[]` contains duplicate `10` entries for unsupported encodings; `probe()` checks `PUR` after power-up but returns the raw register value on failure, which is unusual error propagation.

## `sources/bpf-next/drivers/iio/adc/nct7201.c`
- Purpose: I2C/regmap driver for NCT7201/NCT7202 multi-channel voltage monitors with threshold event support.
- Important symbols/config: dual regmaps split byte-oriented control/status access (`regmap`) from 16-bit VIN/limit registers (`regmap16`); `NCT7201_VOLTAGE_CHANNEL()` attaches rising/falling threshold events per VIN; `nct7201_init_chip()` resets the device, enables channels, caches `vin_mask`, and starts monitoring; event config writes back to `NCT7201_REG_CHANNEL_ENABLE`.
- Dependencies: I2C regmap, IIO events API, optional IRQ for alert delivery.
- Integration role: exports 8 or 12 voltage inputs depending on model data selected from I2C/OF match tables; with IRQ, it exposes threshold configuration and event delivery, otherwise only raw/scale reads.
- Risks/study notes: event enable state is mirrored in cached `vin_mask`, so out-of-band register changes would desynchronize software state; IRQ handler collapses any interrupt-status bits into a single unmodified voltage threshold event code rather than channel-specific events; scale is fixed from datasheet (`0.0004995`) and raw data is masked by `GENMASK(15, 3)`.

## `sources/bpf-next/drivers/iio/adc/npcm_adc.c`
- Purpose: Nuvoton NPCM platform ADC driver with interrupt-driven single-conversion reads, optional external Vref, and SoC-specific resolution/reference data.
- Important symbols/config: `struct npcm_adc_info` defines `data_mask`, internal reference, and resolution for 7xx vs 8xx families; `npcm_adc_read()` selects a channel, starts conversion, waits on `wq`, and hard-resets the block on timeout; `npcm_adc_read_raw()` exposes raw, `FRACTIONAL_LOG2` scale, and computed sample frequency from the divider field.
- Dependencies: MMIO, platform IRQ, clock, reset control, optional regulator `"vref"`.
- Integration role: SoC ADC block driver for `nuvoton,npcm750-adc` and `nuvoton,npcm845-adc`, registered as an IIO direct-mode voltage source with eight channels.
- Risks/study notes: probe computes `adc_sample_hz` from the current divider register but never programs the clock itself; error path calls `clk_disable_unprepare()` even though the clock was fetched with `devm_clk_get()` and never explicitly enabled in this file, so lifecycle expectations come from elsewhere; conversion timeout recovery resets the ADC and immediately re-enables/start-converts, which may hide persistent faults.

## `sources/bpf-next/drivers/iio/adc/nxp-sar-adc.c`
- Purpose: feature-rich NXP SAR ADC driver for S32G2-class hardware, supporting direct reads, triggered buffering, and cyclic DMA-backed software buffering.
- Important symbols/config: register macros are parameterized by base/channel; `nxp_sar_adc_calibration()` powers up, starts calibration, and polls `MSR`; `nxp_sar_adc_read_channel()` enables one channel, arms IRQs, starts raw mode, and waits on completion; buffered capture has two paths: interrupt-driven triggered mode and cyclic DMA mode (`nxp_sar_adc_start_cyclic_dma()`, `nxp_sar_adc_dma_cb()`).
- Dependencies: MMIO, clock framework, DMAEngine, IIO triggered-buffer APIs, completion/spinlock primitives, PM suspend/resume.
- Integration role: SoC ADC block driver that sets documented reset values manually, calibrates at probe, and exposes `INDIO_DIRECT_MODE | INDIO_BUFFER_SOFTWARE`.
- Risks/study notes: buffer code assumes enabled channels live in the low 8-bit group and uses `*active_scan_mask` directly for hardware masks; DMA callback reconstructs channel groups from a circular buffer and relies on residue semantics that the comment explicitly calls fragile; calibration failure is logged but probe continues because `dev_err_probe()` return is discarded, so devices may register with a failed calibration state.

## `sources/bpf-next/drivers/iio/adc/pac1921.c`
- Purpose: IIO driver for the PAC1921 high-side bus/sense/current/power monitor with configurable gains, oversampling, overflow events, and triggered-buffer reads.
- Important symbols/config: private state tracks gain indices (`dv_gain`, `di_gain`), shunt resistance, integration timing, and cached current scales; `pac1921_init()` configures free-running power integration mode and starts integration; `pac1921_data_ready()` gates reads until the first integration period after configuration completes; `read_raw` exposes raw values, per-channel scales, oversampling ratio, and effective sample frequency.
- Dependencies: I2C regmap, regulator `"vdd"`, IIO events and triggered buffers, ACPI DSM or firmware property for shunt resistance.
- Integration role: standalone power monitor integrating bus voltage, shunt voltage, derived current, and derived power into one IIO device with both sysfs and buffer/event interfaces.
- Risks/study notes: data validity is time-based, not interrupt-based, so callers may see `-EBUSY` immediately after reconfiguration or resume; overflow events are synthesized from sticky status and cached previous flags rather than hardware IRQs; current and power scale tables depend on mutable shunt value, which is why this file uses custom ext_info for `scale_available` and `shunt_resistor`.

## `sources/bpf-next/drivers/iio/adc/pac1934.c`
- Purpose: multi-channel PAC1931/32/33/34 power monitor driver exposing energy, instantaneous power, bus voltage, shunt current, and averaged variants, with ACPI/firmware channel description and periodic refresh management.
- Important symbols/config: `struct pac1934_chip_info` caches channel topology, shunts, bipolar mode, energy enable state, and a register snapshot; `pac1934_reg_snapshot()` performs the core decode of the 76-byte measurement window into per-channel signed/unsigned values and accumulates `energy_sec_acc[]`; `pac1934_chip_configure()` programs channel enable, bipolar flags, sample rate, and schedules periodic `REFRESH`.
- Dependencies: raw I2C/SMBus transactions, IIO core/sysfs, delayed work, ACPI DSM or DT child-node properties for shunts/labels/bipolar flags.
- Integration role: dynamically builds IIO channels only for enabled physical rails, with custom per-channel shunt sysfs attributes and device-variant fallback from either silicon ID or match data.
- Risks/study notes: freshness is cache-based (`PAC1934_MIN_POLLING_TIME_MS`) plus periodic work to avoid accumulator saturation; register layout is non-contiguous, so the driver uses a custom low-level read helper and manual offset walking; energy accumulation is maintained in software on top of hardware `VPOWER_ACC`, and signed handling depends on `bi_dir[]`, making channel-configuration correctness critical.
