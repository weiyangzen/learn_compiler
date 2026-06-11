## `sources/bpf-next/drivers/iio/adc/palmas_gpadc.c`
- TI Palmas GPADC IIO driver providing direct reads plus threshold events via the PMIC AUTO conversion paths. It supports both raw ADC codes and per-channel “processed” values using trim-based calibration.
- Core state lives in `struct palmas_gpadc`; per-channel trim/calibration metadata lives in `struct palmas_gpadc_info`, populated by the static `palmas_gpadc_info[]` table and used by `palmas_gpadc_calibrate()` / `palmas_gpadc_get_calibrated_code()`.
- Runtime flow is `palmas_gpadc_read_prepare()` -> `palmas_gpadc_start_conversion()` -> `palmas_gpadc_read_done()`, with completion signaled by `palmas_gpadc_irq()`. Threshold events are configured through `event0`/`event1`, `palmas_adc_configure_events()`, and `palmas_gpadc_irq_auto()`.
- Device configuration comes from platform data or DT properties `ti,channel0-current-microamp`, `ti,channel3-current-microamp`, and `ti,enable-extended-delay`; probe also wires three IRQs and registers the IIO device.
- Integration depends on the Palmas MFD register helpers (`palmas_read/write/update_bits/bulk_read`) and IIO event infrastructure (`iio_push_event`, per-channel event specs).
- Risks/study notes: `palmas_gpadc_info[]` is static global data but its `gain/offset/gain_error` fields are mutated per device, so multiple instances would share calibration state. `palmas_gpadc_read_done()` runs even when the channel was already freerunning, which looks capable of stopping/masking AUTO conversions after a read. Probe calls `palmas_gpadc_calibrate()` but ignores failures.

## `sources/bpf-next/drivers/iio/adc/qcom-pm8xxx-xoadc.c`
- Qualcomm PM8xxx “XOADC” driver for several older PMIC variants (`pm8018`, `pm8038`, `pm8058`, `pm8921`). It exposes DT-declared channels through IIO and calibrates both absolute and ratiometric measurement graphs at probe time.
- Important configuration is encoded in large variant-specific `xoadc_channel` tables plus `struct xoadc_variant`, which capture AMUX selection, premux/prescale bits, prescale ratios, channel type, and scale function.
- Conversion flow is centered on `pm8xxx_read_channel_rsv()`: select AMUX/premux, program RSV/ratiometric reference, configure decimation, enable arbiter, trigger, wait for IRQ completion, and read `ADC_ARB_USRP_DATA0/1`. `pm8xxx_calibrate_device()` then builds the `vadc_linear_graph` entries from required reference channels.
- DT child nodes must provide `reg = <pre_scale_mux amux_channel>` and can optionally set `qcom,ratiometric` and `qcom,decimation`. Probe also requires a parent regmap, a `xoadc-ref` regulator, and an IRQ.
- Scaling and DT decoding depend on `qcom-vadc-common` (`qcom_vadc_scale()`, `qcom_vadc_decimation_from_dt()`), making this file the hardware transport/configuration layer rather than the conversion-math owner.
- Risks/study notes: `struct pm8xxx_chan_info.amux_ip_rsv` is described and later consumed, but this file never initializes it from either DT or `hwchan->amux_ip_rsv`; normal ratiometric reads therefore look likely to use zeroed/default RSV state. Comments repeatedly note incomplete vendor documentation and “needs testing”, so channel tables are partially reconstructed rather than authoritative.

## `sources/bpf-next/drivers/iio/adc/qcom-spmi-adc5-gen3.c`
- Qualcomm SPMI ADC5 Gen3 driver using SDAM-backed handshakes and PBS-managed conversion requests. It also exports helper APIs for sibling drivers and optionally spawns an auxiliary thermal-monitor device.
- `struct adc5_chip` owns common device data, channel properties, IIO channel specs, completion/locking, and optional TM integration (`handler`, `tm_aux`). Child-node parsing fills `adc5_channel_common_prop` fields such as virtual SID/channel, decimation, prescale, settle time, averaging, calibration mode, and TM participation.
- Immediate conversions go through `adc5_gen3_do_conversion()`: wait for handshake readiness via `adc5_gen3_poll_wait_hs()`, write config registers in `adc5_gen3_configure()`, wait for interrupt completion, read result with `adc5_gen3_read_voltage_data()`, then clear EOC using `adc5_gen3_status_clear()`.
- The IRQ handler is richer than older Qualcomm ADC drivers: it inspects `STATUS1`/`EOC_STS`, clears conversion faults, completes direct-read requests for preconfigured channel 0, and forwards threshold-monitor events by invoking the registered auxiliary callback.
- Integration relies on `qcom-adc5-gen3-common.h`, `qcom_vadc_common` scaling helpers (`qcom_adc5_hw_scale()`), auxiliary bus support, and DT child nodes describing channels under a multi-SDAM parent.
- Risks/study notes: the static `adc5_gen3_chans_pmic[]` table marks `ADC5_GEN3_USB_SNS_V_16` and `ADC5_GEN3_VIN_DIV16_MUX` as `IIO_TEMP` while using default voltage scaling, which is visibly suspicious. Probe logs TM auxiliary creation failure but does not abort, so direct ADC reads can work while TM integrations silently remain unavailable.

## `sources/bpf-next/drivers/iio/adc/qcom-spmi-adc5.c`
- Qualcomm ADC5/ADC7 IIO driver for SPMI PMICs, with support for multiple hardware families through `adc5_data_pmic`, `adc7_data_pmic`, and `adc5_data_pmic_rev2`.
- Key state is `struct adc5_chip` plus per-channel `struct adc5_channel_prop`; DT parsing fills channel number, optional SID, decimation, prescale, settle time, averaging, calibration method, and label. The `reg` property is treated as a virtual channel for ADC7 (`sid << 8 | channel`).
- Conversion is split by hardware generation: `adc5_configure()` + `adc5_do_conversion()` for classic ADC5, and `adc7_configure()` + `adc7_do_conversion()` for ADC7. Both paths serialize access with `lock`, use completion-or-polling for EOC, then feed raw codes into `qcom_adc5_hw_scale()`.
- Channel metadata tables (`adc5_chans_pmic`, `adc7_chans_pmic`, `adc5_chans_rev2`) define IIO type, DT-visible datasheet names, default prescale indices, and hardware-calibrated scaling functions.
- Integration depends on parent regmap access plus helpers from `qcom-vadc-common` for prescaling, averaging, decimation, settle-time parsing, and hardware-code scaling.
- Risks/study notes: the conversion abstraction carries both `data_volt` and `data_cur`, but this file only ever reads voltage data and never uses `data_cur`, so current-specific paths look unfinished. `adc7_do_conversion()` ignores the return value from `wait_for_completion_timeout()` and only checks status afterward, which weakens timeout/error reporting compared with the ADC5 path.

## `sources/bpf-next/drivers/iio/adc/qcom-spmi-iadc.c`
- Qualcomm SPMI current-ADC driver exposing two IIO current channels backed by internal and external sense resistors. Unlike the voltage ADC drivers, its read path already returns converted current values rather than raw ADC codes.
- `struct iadc_chip` stores regmap/base, optional polling mode, calibrated `gain`, per-channel `offset[]`, and sense-resistor values `rsense[]`. `iadc_update_offset()` performs the essential startup calibration by measuring dedicated gain/offset channels.
- Conversion programming is straightforward: `iadc_configure()` sets mode, channel, decimation, settle delay, averaging, enables the ADC, and asserts `IADC_CONV_REQ_SET`; `iadc_do_conversion()` waits for EOC, reads the 16-bit sample, then powers the block down.
- Probe validates peripheral type/subtype/revision, reads internal-resistor deviation from `IADC_NOMINAL_RSENSE`, honors optional DT property `qcom,external-resistor-micro-ohms`, resets the block, optionally requests IRQ wake support, and runs the offset/gain calibration before registering IIO.
- Integration is self-contained apart from regmap/IRQ/OF dependencies; unlike the Qualcomm VADC family it does not use `qcom-vadc-common`.
- Risks/study notes: `IIO_CHAN_INFO_RAW` returns computed current in microamps, not a hardware code, so consumers must not assume “raw” means ADC counts. `iadc_do_conversion()` itself is unlocked; correctness currently depends on callers holding `iadc->lock` or running during single-threaded probe.

## `sources/bpf-next/drivers/iio/adc/qcom-spmi-rradc.c`
- Round-robin ADC driver for PMI8998/PM660 PMICs, exposing a fixed set of dedicated channels such as battery ID, battery therm, skin temp, USB/DC voltage/current, die temp, charger temp, and GPIO voltage.
- Channel behavior is table-driven through `struct rradc_channel`: each entry provides register offsets, readiness/status registers, optional trigger info, and an optional `scale_fn` for channels that need custom processed output (`rradc_post_process_batt_id()`).
- Sampling is mostly “read already-running state” rather than per-request conversion setup. `rradc_do_conversion()` optionally triggers continuous mode for channels that need it (`USBIN_V`, `DIE_TEMP`, `BATT_ID`), waits for readiness, performs a coherent double-read via `rradc_read()`, and postselects the active battery-ID current range.
- Scale/offset reporting is implemented through IIO `read_raw` with custom logic in `rradc_read_scale()` and `rradc_read_offset()`. Charger-temperature coefficients depend on PMIC subtype and fab ID via `qcom_pmic_get()` and `rradc_get_fab_coeff()`.
- Integration depends on parent regmap access and PMIC identification from `soc/qcom/qcom-spmi-pmic.h`; there is no IRQ/completion path because the hardware maintains rolling measurements.
- Risks/study notes: the processed-read branch is visibly wrong: `*val = chan->scale_fn(chip, adc_code, val);` stores the helper’s return code (typically `0`) into the output and discards the computed processed value written through `val`. Channel readiness failures intentionally surface as `-ENODATA`, so absent external inputs are treated as unavailable rather than zero.

## `sources/bpf-next/drivers/iio/adc/qcom-spmi-vadc.c`
- Older Qualcomm SPMI voltage-ADC driver with probe-time calibration from four mandatory reference channels. It exposes per-DT channels as either raw ADC codes or processed physical values.
- `struct vadc_priv` owns the channel list, calibration graphs, optional polling mode, and synchronization. `vadc_chans[]` is a large unified channel catalog keyed directly by datasheet channel number and paired with scaling-function metadata.
- Conversion flow is `vadc_configure()` -> `vadc_set_state(true)` -> `VADC_CONV_REQ_SET` -> completion/poll wait -> `vadc_read_result()` -> `vadc_set_state(false)`. `vadc_measure_ref_points()` then populates both absolute and ratiometric `vadc_linear_graph` entries from `REF_1250MV`, `REF_625MV` or `SPARE1`, `VDD_VADC`, and `GND_REF`.
- DT child nodes can override `qcom,decimation`, `qcom,pre-scaling`, `qcom,hw-settle-time`, `qcom,avg-samples`, and `qcom,ratiometric`; otherwise defaults come from the static channel table and local parsing helpers.
- Integration leans heavily on `qcom-vadc-common` for scale conversion and generic DT decoding concepts, but this file owns the older per-conversion programming model and probe-time graph measurement.
- Risks/study notes: the driver hard-fails probe unless all reference channels are declared and readable, so DT omissions or transient reference-channel failures make the whole ADC unavailable. Field `are_ref_measured` is present but unused in the visible code.

## `sources/bpf-next/drivers/iio/adc/qcom-vadc-common.c`
- Shared conversion-math and DT-helper library for Qualcomm ADC families. It centralizes lookup tables, interpolation, calibration-graph math, ADC5 full-scale-code math, and exported helpers used by multiple drivers in this group.
- Important symbols are the thermistor/die-temp tables (`adcmap_100k_104ef_104fb*`, `adcmap7_die_temp`, `adcmap7_100k`), the legacy graph-based scaling entrypoint `qcom_vadc_scale()`, and the newer hardware-calibrated ADC5 entrypoint `qcom_adc5_hw_scale()`.
- The file cleanly separates two scaling models: older VADC/XOADC drivers use measured line graphs (`struct vadc_linear_graph`) plus `qcom_vadc_scale_*()`, while ADC5/ADC7 drivers use family-specific full-scale-code calculations and `scale_adc5_fn[]`.
- It also exports DT parsing helpers for prescaling, hardware settle time, averaging, and decimation (`qcom_adc5_prescaling_from_dt()`, `qcom_adc5_hw_settle_time_from_dt()`, `qcom_adc5_avg_samples_from_dt()`, `qcom_adc5_decimation_from_dt()`, `qcom_vadc_decimation_from_dt()`), plus temperature-to-threshold helpers for ADC_TM use.
- Integration role: this is the shared ABI/behavior layer that keeps per-driver files small and consistent; mistakes here affect many Qualcomm ADC drivers at once.
- Risks/study notes: `qcom_vadc_scale_code_voltage_factor()` clamps codes above `VADC5_MAX_CODE` to zero, which hides out-of-range/underflow-like conditions behind plausible low readings. Correct scale-function selection is critical because the same raw code can be mapped through very different thermistor or voltage models.

## `sources/bpf-next/drivers/iio/adc/rcar-gyroadc.c`
- Renesas R-Car GyroADC controller driver for external ADC frontends. It does not program per-request conversions; instead it configures the controller once, starts continuous sampling, and exposes register snapshots through IIO.
- Child DT nodes determine operating mode and channel layout using `rcar_gyroadc_child_match[]`: mode 1 for Fujitsu `mb88101a`, mode 2 for several SPI ADCs, and mode 3 for Maxim parts. `rcar_gyroadc_parse_subdevs()` enforces that all populated children use the same mode and collects per-channel `vref` regulators.
- Hardware setup is in `rcar_gyroadc_hw_init()` / `rcar_gyroadc_hw_start()` / `rcar_gyroadc_hw_stop()`. Clock timing depends on mode and IF clock rate, and mode selection also determines sample width and the static IIO channel table.
- Integration includes runtime PM, clocks, optional extra interrupt block handling for model `r8a7792`, and a debugfs register accessor. Raw reads use `iio_device_claim_direct()` and runtime resume to safely snapshot the continuously updated data registers.
- This file is controller-centric: it bridges DT-described external ADC topology into a single IIO device rather than implementing a conventional on-chip SAR conversion flow.
- Risks/study notes: the probe code temporarily rewrites `dev->of_node` to fetch child regulators, which is unusual and fragile if helpers assume a stable node. Missing `vref` on any declared child aborts probe. Returned raw samples are snapshots from continuously running hardware, not tightly synchronized single-shot conversions.

## `sources/bpf-next/drivers/iio/adc/rn5t618-adc.c`
- ADC driver for the RICOH RN5T618 PMIC family. It supports single conversions, 4-sample averaged conversions, per-channel scale reporting, and publishes a small IIO mapping table for companion power drivers.
- Core control is via `RN5T618_ADCCNT3`: channel select, `AVG`, `GODONE`, and `AUTO`. `rn5t618_adc_read()` selects a channel, enables the end-of-conversion IRQ, starts a single conversion, waits on a completion, and reads a 12-bit result with `rn5t618_read_adc_reg()`.
- Channel scaling is encoded in `rn5t618_ratios[]`, which adjust the fixed 2.5 V reference for battery, adapter, USB, system, thermistor, and limit-monitor channels.
- Integration uses the parent `struct rn5t618`, regmap, regmap-IRQ translation (`regmap_irq_get_virq()`), threaded IRQ completion handling, and `devm_iio_map_array_register()` for consumer mappings.
- The driver explicitly disables any preexisting auto-conversion mode at probe before registering the IIO device.
- Risks/study notes: the provided macro `RN5T618_ADC_CHANNEL` ends with `.indexed = 1.` which is a visible syntax/initializer error in this snippet. Scale computation is purely formula-based with a fixed reference; no trim/calibration path is visible.

## `sources/bpf-next/drivers/iio/adc/rockchip_saradc.c`
- Rockchip SAR ADC driver supporting several SoC generations through `struct rockchip_saradc_data`. It exposes direct reads and a triggered buffer, with variant-specific register programming for v1 and v2 controller blocks.
- Variant tables select channel layouts, resolution, default ADC clock, and callbacks for `start`, `read`, and optional `power_down`. v2 hardware uses reset + per-channel data registers; v1 uses a simpler single-result register and explicit power-down.
- `rockchip_saradc_conversion()` serializes single conversions with a completion signaled by `rockchip_saradc_isr()`. `read_raw` reports raw samples and scale derived from the live `vref` regulator voltage and per-channel `realbits`.
- Probe wires clocks, optional reset, vref regulator, IRQ, triggered-buffer support, and a regulator notifier that updates `uv_vref` on voltage-change events. OF matching selects among classic SARADC, RK3066 TSADC-style, RK3399, RK3528, RK3562, RK3568, and RK3588 data tables.
- Integration role is broader than plain direct reads: the triggered handler iterates active channels and pushes a timestamped scan, so the device can feed buffered consumers.
- Risks/study notes: buffer scans are assembled by sequential single-channel conversions, not simultaneous sampling. Suspend/resume manually toggles clocks and regulator even though probe acquires some resources via always-enabled devm helpers, so lifecycle assumptions deserve scrutiny when debugging power behavior.

## `sources/bpf-next/drivers/iio/adc/rohm-bd79112.c`
- Combined SPI ADC/GPIO driver for the ROHM BD79112 signal monitoring hub. Up to 32 multiplexed pins can be exposed as ADC inputs, GPIOs, or a mixture of both.
- The transport layer is a custom regmap backed by bespoke SPI read/write framing: ADC and register reads use a two-transfer message with chip-select toggling, while register writes use a single 16-bit command. `bd79112_reg_read()` treats ADC channels as read-only “registers”.
- IIO setup uses a generic single-ended channel allocator (`devm_iio_adc_device_alloc_chaninfo_se`) and a shared channel template. Any pins not claimed as ADC channels are converted into GPIOs using `gpio_valid_mask` plus a `gpio_chip` implementation that manipulates the BD79112 GPIO enable/value registers.
- Probe enables `vdd` and `iovdd`, prebuilds optimized SPI messages, optionally registers the ADC device, computes which pins remain as GPIOs, defaults those pins to GPI, and finally registers the GPIO chip.
- Integration depends on IIO ADC helper allocation, regmap caching, SPI optimized messages, and combined IIO/GPIO exposure from one physical device.
- Risks/study notes: ADC reads return the full 16-bit word from `read_rx`, but the driver never masks off `BD79112_ADC_STATUS_FLAG` or the unused bits before returning `IIO_CHAN_INFO_RAW`; reading a pin currently muxed as GPIO can therefore corrupt the reported raw value instead of surfacing a separate status/error. The design assumes pin muxing is static after probe; out-of-band GPIO register changes would make ADC results ambiguous.
