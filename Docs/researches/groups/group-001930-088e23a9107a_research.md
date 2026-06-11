## `sources/bpf-next/drivers/iio/adc/at91-sama5d2_adc.c`
Purpose: modern AT91/Microchip IIO ADC driver for `sama5d2` and `sama7g5`, covering direct reads, triggered buffers, optional DMA, touchscreen channels on SAMA5D2, and temperature sensing on SAMA7G5.

Important symbols/configuration:
- `struct at91_adc_reg_layout` abstracts per-SoC register maps; `sama5d2_layout` and `sama7g5_layout` are the core ABI split.
- `struct at91_adc_platform` describes channel tables, oversampling masks, trigger count, touch/temp support, and real bit width.
- Channel macros build IIO ABI: single-ended, differential, touch, pressure, and temp channels; note the preserved scan-index gap for SAMA5D2 differential ABI.
- DT / firmware properties consumed in probe: `atmel,min-sample-rate-hz`, `atmel,max-sample-rate-hz`, `atmel,startup-time-ms`, `atmel,trigger-edge-type`. Temperature calibration uses NVMEM cell `"temperature_calib"`.

Dependencies and integration:
- Heavy IIO integration: direct mode, triggered buffer, own trigger registration, sysfs FIFO watermark attrs, `fwnode_xlate`.
- Runtime PM, clocks, regulators, DMAengine, NVMEM, pinctrl, IRQs, and devicetree match data drive most behavior.
- Touch mode is implemented as a special buffered path using the ADC’s touchscreen engine, while normal scan buffers use either IRQ-driven reads or cyclic DMA.

Risks:
- Many mode interactions: direct conversion, hardware trigger, DMA, touchscreen, and temperature reconfiguration all share hardware state; locking and PM ordering are critical.
- `at91_adc_temp_sensor_configure()` temporarily overrides sample rate and oversampling globally; concurrent buffered activity would be problematic, so correctness depends on direct-mode exclusion.
- DMA timestamping is reconstructed from buffer progress rather than hardware timestamps, so timing accuracy depends on interrupt cadence and watermark behavior.
- There is SoC-specific errata handling around separate EOC registers; changing register write paths carelessly could break some parts.

Study notes:
- Good entry points: `at91_adc_probe()`, `at91_adc_hw_init()`, `at91_adc_buffer_prepare()`, `at91_adc_interrupt()`.
- The file is effectively two drivers behind one implementation: SAMA5D2 touchscreen-centric and SAMA7G5 temperature-sensor-centric.
- Oversampling handling is notable: hardware result width changes with OSR, then software left-shifts to match fixed IIO `realbits`.

## `sources/bpf-next/drivers/iio/adc/at91_adc.c`
Purpose: older AT91 ADC driver family for `at91sam9260`, `at91sam9rl`, `at91sam9g45`, `at91sam9x5`, and `sama5d3`, supporting classic ADC reads, triggered capture, and touchscreen input-device integration.

Important symbols/configuration:
- Register definitions are flat macros, unlike the newer layout-struct approach.
- `struct at91_adc_caps` is the SoC capability table: register offsets, resolution, startup calculation, trigger list, touchscreen support, and TSMR presence.
- `at91_adc_channel_init()` builds IIO channels dynamically from DT bitmask `atmel,adc-channels-used`, reserving low channels for touchscreen if enabled.
- DT properties include `atmel,adc-use-external-triggers`, `atmel,adc-startup-time`, `atmel,adc-sample-hold-time`, `atmel,adc-vref`, optional `atmel,adc-use-res`, and touchscreen properties such as `atmel,adc-ts-wires` / `atmel,adc-ts-pressure-threshold`.

Dependencies and integration:
- Integrates with both IIO and input subsystems: ADC channels are exposed through IIO, touchscreen through `input_dev`.
- Uses `adc_clk` and `adc_op_clk`, IRQ handlers split between RL-style and 9x5-style touchscreen/ADC hardware.
- Triggered buffer support is disabled when touchscreen is enabled because both need trigger register ownership.

Risks:
- Dynamic channel creation plus touchscreen channel reservation makes ABI dependent on DT configuration rather than a fixed per-SoC table.
- Buffer enable allocates `st->buffer` in trigger state transitions rather than probe time, so repeated enable/disable cycles must remain balanced.
- Touchscreen and ADC triggering are mutually exclusive in this design; users expecting both simultaneously will not get it.
- Resume path only re-enables `clk`, not all ADC state from scratch, so correctness depends on hardware retention plus the initial mode register programming done in probe.

Study notes:
- Compare with `at91-sama5d2_adc.c`: same vendor family, but this file reflects an older architecture and more input-subsystem coupling.
- Key flow points: `at91_adc_probe()`, `at91_adc_trigger_init()`, `at91_adc_read_raw()`, `at91_adc_9x5_interrupt()` / `at91_adc_rl_interrupt()`.

## `sources/bpf-next/drivers/iio/adc/axp20x_adc.c`
Purpose: regmap-backed ADC driver for multiple X-Powers PMIC families (`AXP192`, `AXP20x`, `AXP22x`, `AXP717`, `AXP813`) exposing power, temperature, TS, GPIO, and battery measurements via IIO.

Important symbols/configuration:
- `struct axp_data` is the per-chip descriptor: `iio_info`, channel array, enable-register masks, ADC-rate function, and IIO consumer maps.
- Channel tables encode family-specific differences in channel numbering, address registers, and raw/scale/offset support.
- `axp*_adc_raw()`, `axp*_adc_scale()`, and `axp*_adc_offset()` provide family-specific conversion logic; AXP717 is notable for its shared `AXP717_ADC_DATA_H` muxed channel.
- Probe enables ADC blocks using `adc_en1` / `adc_en2` masks and sets a default rate of `100` via family-specific rate encoders when available.

Dependencies and integration:
- Depends on parent `axp20x_dev` MFD-provided `regmap`.
- Registers IIO consumer maps so other drivers like power-supply consumers can look up ADC channels by label.
- Uses `axp20x_read_variable_width()` and PMIC register constants from the MFD headers rather than direct MMIO.

Risks:
- Probe ignores return values from some `regmap_write()` / `adc_rate()` calls, so partial hardware-init failures could be silent.
- AXP717 per-read mux selection writes `AXP717_ADC_DATA_SEL` without serialization beyond the IIO read path; concurrent consumers would rely on IIO core serialization behavior.
- Several channels intentionally leave scale/offset undefined; userspace must not assume all voltage/current/temp channels are fully calibrated.
- Cleanup disables ADC blocks unconditionally, which is simple but could surprise other in-kernel users if the ADC block were ever shared outside this driver model.

Study notes:
- Best way to read this file is by family: data tables first, then raw/scale/offset functions, then common probe/remove.
- The IIO map arrays are important integration glue, especially for power-supply drivers.

## `sources/bpf-next/drivers/iio/adc/axp288_adc.c`
Purpose: minimal AXP288 PMIC ADC driver for direct raw reads, with special handling for the shared TS/GPADC current source and platform quirks around TS bias.

Important symbols/configuration:
- `AXP288_ADC_EN_MASK` enables all ADCs except TS by default to avoid disturbing charger/fuel-gauge behavior.
- `struct axp288_adc_info` stores `regmap`, a mutex, and `ts_enabled` state.
- `axp288_adc_set_ts()` temporarily switches TS current-source mode to `ONDEMAND` for `AXP288_GP_ADC_H`, then restores it; this is the core hardware workaround.
- DMI quirk table `axp288_adc_ts_bias_override` force-programs TS bias current for specific broken-firmware systems.

Dependencies and integration:
- Uses parent `axp20x_dev` regmap from the AXP MFD.
- Registers IIO maps for battery, PMIC temp, GPADC/system temp, and charge-current consumers.
- Exposes only raw reads; no scale/offset callbacks are provided here.

Risks:
- GPADC correctness depends on correct TS-current switching and settling delay; failures only log generic errors.
- ADC stays enabled even during suspend by design to preserve internal fuel-gauge functionality, so this driver intentionally prioritizes PMIC behavior over aggressive power saving.
- Only raw values are exported, leaving conversion responsibility to consumers or higher layers.

Study notes:
- Small file; focus on `axp288_adc_initialize()` and `axp288_adc_set_ts()` to understand the hardware-sharing constraint.
- The DMI override list is part of functional correctness, not just cosmetic platform quirk handling.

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

## `sources/bpf-next/drivers/iio/adc/berlin2-adc.c`
Purpose: Marvell Berlin2 ADC driver providing direct voltage reads and one processed temperature channel, backed by a syscon-managed ADC/temperature-sensor block and two separate IRQ lines.

Important symbols/configuration:
- `BERLIN2_SM_CTRL`, `BERLIN2_SM_ADC_STATUS`, `BERLIN2_SM_TSEN_STATUS`, and related bitfields define separate ADC and TSEN control paths.
- `struct berlin2_adc_priv` uses a shared waitqueue/flag/data slot for both ADC and temperature-sensor reads.
- Channel 6 is exposed as `IIO_TEMP` with `IIO_CHAN_INFO_PROCESSED`; conversion is `((temp * 100000) / 264 - 270000)` after sign-adjusting 12-bit data.

Dependencies and integration:
- Uses `syscon_node_to_regmap(of_get_parent(...))`, so the ADC lives in a larger shared system-manager register space.
- Two named IRQs are required: `"adc"` and `"tsen"`.
- Direct-mode only; timestamp channel exists in `channels[]` but no buffered path is implemented.

Risks:
- ADC and TSEN share one `data_available` flag and one `data` slot; mutex serialization avoids overlap, but future parallel expansion would need care.
- Temperature-sensor configuration uses hardcoded trim and settling values with no DT tuning.
- The timestamp channel is present despite lack of buffer support, which is unusual and worth checking against userspace expectations.

Study notes:
- The file is short and split cleanly into `berlin2_adc_read()` and `berlin2_adc_tsen_read()`.
- Because it uses syscon parent registers, this driver should be studied together with its parent MFD/syscon binding if broader integration matters.

## `sources/bpf-next/drivers/iio/adc/cc10001_adc.c`
Purpose: Cosmic Circuits ADC driver for an 8-channel 10-bit ADC, supporting direct reads and triggered buffered acquisition by polling end-of-conversion/status registers.

Important symbols/configuration:
- Hardware is very simple: write channel/mode to `CC10001_ADC_CONFIG`, poll `CC10001_ADC_EOC` and `CC10001_ADC_CHSEL_SAMPLED`, read `CC10001_ADC_DDATA_OUT`.
- `struct cc10001_adc_device` stores MMIO base, clock, vref regulator, scan buffer, sharing mode, and nanosecond delays derived from ADC clock.
- DT property `adc-reserved-channels` marks the ADC as shared and removes channels from the visible map.

Dependencies and integration:
- Uses IIO triggered buffer helpers; the trigger handler simply iterates active channels, starts one-shot conversions, polls completion, and pushes timestamped data.
- Depends on a `vref` regulator and an `adc` clock; direct-mode scale is computed from live regulator voltage.
- When shared with other CPUs/consumers, the ADC is powered up permanently; otherwise power is toggled per access.

Risks:
- Polling is bounded by `CC10001_MAX_POLL_COUNT`; if clocking/timing assumptions are wrong, reads fail as `CC10001_INVALID_SAMPLED`.
- Buffered acquisition performs sequential per-channel single-shot reads, so samples in one scan are not simultaneous.
- The `shared` mode changes power semantics substantially; external users must coordinate channel ownership via DT only, not runtime arbitration.

Study notes:
- `cc10001_adc_poll_done()` and the `start_delay_ns` / `eoc_delay_ns` calculations are the critical hardware-timing pieces.
- `update_scan_mode()` reallocates the scan buffer each time; that is normal here because scan layout is dynamic.

## `sources/bpf-next/drivers/iio/adc/cpcap-adc.c`
Purpose: Motorola CPCAP PMIC ADC driver exposing raw and processed readings for battery, USB, thermals, and current-sense channels, including hardware calibration and per-board timing profiles.

Important symbols/configuration:
- `struct cpcap_adc_ato` holds undocumented timing fields used to program `ADCC1/ADCC2`; board compatibility data selects one profile.
- `bank_phasing[]` and mutable `bank_conversion[]` implement per-channel alignment, scaling, and calibration offsets.
- `cpcap_adc_calibrate()` calibrates `CHG_ISENSE` and `BATTI` using ADC calibration registers and thresholds, with vendor-specific behavior (`ST` vs `TI`).
- Processed temperature for `AD0`/`AD3` uses `temp_map[]`, except ST die temp on `AD3` uses a special formula.

Dependencies and integration:
- Regmap comes from parent CPCAP MFD; vendor is queried with `cpcap_get_vendor()`.
- Uses a named threaded IRQ `"adcdone"` and a waitqueue for completion.
- IIO direct mode and software buffer mode are declared, but the visible file only implements direct reads.

Risks:
- Timing/control semantics are poorly documented in-code; many bitfields are annotated as “please document when using these.”
- Calibration mutates global `bank_conversion[]`, so the driver assumes a single device instance or uniform calibration semantics per module load.
- Processed values depend on phasing, calibration, vendor, and board ATO profile; regressions are easy if any table entry changes.
- Several module metadata strings are malformed in the visible snippet (missing quote in author), so the file merits syntax-level verification.

Study notes:
- This is a table-driven driver with a lot of board and vendor policy encoded in data, not just mechanics.
- Start with `cpcap_adc_read()`, then follow `cpcap_adc_start_bank()`, `cpcap_adc_read_bank_scaled()`, `cpcap_adc_phase()`, and `cpcap_adc_convert()`.

## `sources/bpf-next/drivers/iio/adc/da9150-gpadc.c`
Purpose: Dialog DA9150 GPADC driver for charger-/PMIC-related channels, reading one conversion at a time through device registers and an IRQ-backed completion.

Important symbols/configuration:
- `enum da9150_gpadc_hw_channel` maps the PMIC’s low/high register pair encoding; exported IIO channels use a cleaner logical enum.
- `da9150_gpadc_read_adc()` writes `DA9150_GPADC_MAN` to enable a manual measurement on one muxed channel, waits up to 5 ms for IRQ completion, then reads `DA9150_GPADC_RES_A/B`.
- Some channels return processed physical units directly: GPIO/VSYS/VBUS voltages and IBUS current. Others expose raw/scale/offset pairs (`VBAT`, junction temperatures).

Dependencies and integration:
- Built atop the DA9150 MFD API (`da9150_reg_write`, `da9150_bulk_read`) and a named IRQ `"GPADC"`.
- Registers IIO consumer maps used by the DA9150 charger driver.
- Direct-mode only; serialization is via a mutex plus completion.

Risks:
- `wait_for_completion_timeout()` return value is ignored; timeout is inferred only from the later `RUN_MASK` check, so spurious slow-completion cases depend on device status rather than completion result.
- Processed-vs-raw IIO semantics are mixed per channel; consumers need to inspect channel capabilities carefully.
- No explicit error handling is shown for MFD register access failures in `da9150_gpadc_read_adc()`.

Study notes:
- Small, straightforward file; the key design choice is using `IIO_CHAN_INFO_PROCESSED` for already-converted electrical units on several channels.
- The dual enums are worth tracking: exported logical channel IDs differ from raw hardware selector IDs.

## `sources/bpf-next/drivers/iio/adc/dln2-adc.c`
Purpose: IIO driver for the DLN-2 USB ADC adapter, supporting direct reads and periodic buffered scans via device-generated condition-met events.

Important symbols/configuration:
- Device protocol commands are encoded as `DLN2_CMD(...)`; nearly all functionality goes through `dln2_transfer*()` RPC-style exchanges.
- `struct dln2_adc` stores a cached sample period, a single trigger source channel, and a compact demux table translating the device’s fixed 8-channel payload into the active IIO scan layout.
- `dln2_adc_set_chan_period()` configures per-channel event generation; the driver elects the first enabled channel as the shared periodic trigger source.
- Scale is fixed at 3.3 V / 10 bits as `IIO_VAL_INT_PLUS_NANO`.

Dependencies and integration:
- Depends on the DLN2 MFD/transport layer and its async event callback registration.
- Uses an immutable IIO trigger owned by the device; event callback calls `iio_trigger_poll()`, trigger handler fetches all channel values in one command to keep scans synchronized.
- Active scan masks are reflected back into device channel enable state via `update_scan_mode()`.

Risks:
- Periodic buffering is built on one arbitrated trigger channel; if firmware treats per-channel timing/config differently, this abstraction may hide hardware limitations.
- `sample_period` is stored in milliseconds and clamped to `65535`; higher requested rates silently quantize through integer inversion.
- Demux logic assumes the device returns a dense fixed-order array of 8 little-endian 16-bit samples; any firmware ABI drift would corrupt scans.

Study notes:
- `dln2_adc_update_demux()` and `dln2_adc_trigger_h()` are the interesting parts; the rest is transport plumbing.
- Direct reads temporarily enable both port and channel, then issue `GET_VAL` twice because the first read after enable is known to return zero.

## `sources/bpf-next/drivers/iio/adc/envelope-detector.c`
Purpose: synthetic IIO device that estimates the peak level of an alternating input using a DAC output and comparator IRQ, effectively implementing a binary-search envelope detector in software.

Important symbols/configuration:
- `struct envelope` holds DAC channel handle, comparator IRQ settings, binary-search state (`high/low/level`), inversion mode, and compare interval.
- `envelope_detector_setup_compare()` drives the search: set a safe DAC value, clear the comparator latch, set the candidate DAC level, then schedule a delayed timeout to inspect whether comparator fired.
- `envelope_detector_comp_latch()` plus `envelope_detector_comp_isr()` implement a one-bit latched comparator event with IRQ disabling/re-enabling to avoid interrupt floods.
- User-tunable ext_info attributes: `invert` and `compare_interval`.

Dependencies and integration:
- Consumes another IIO channel named `"dac"` and assumes it is `IIO_VOLTAGE`.
- Uses `iio_write_channel_raw`, `iio_read_max_channel_raw`, and `iio_read_channel_scale` from the DAC provider.
- Comparator is an external IRQ line, with trigger polarity inverted dynamically when `invert` is changed.

Risks:
- The completion object is initialized once and never visibly reinitialized before each raw read; if a prior read completed, later `wait_for_completion()` may return immediately. That is a likely correctness bug unless completion semantics are reset elsewhere.
- Binary search accuracy and latency depend on `compare_interval`; too small risks false negatives, too large makes reads slow.
- IRQ trigger inversion assumes the opposite trigger type can be derived from the existing one; unusual IRQ configurations may not map cleanly.
- This is a virtual measurement device: correctness depends on analog comparator/DAC wiring and settling behavior not modeled in the driver.

Study notes:
- The driver is best understood as a small asynchronous state machine, not as a normal ADC driver.
- Focus on the comparator latch pattern and the binary-search termination rule (`high == low + 1`).
