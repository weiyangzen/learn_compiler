## `sources/bpf-next/drivers/iio/adc/stm32-dfsdm-adc.c`
- Purpose: IIO/Audio frontend for STM32 DFSDM filters. It turns DFSDM channels/filters into either an ADC-style IIO device or a PDM audio capture path, with direct reads, buffered DMA, optional hardware triggers, and exported buffer callbacks for ASoC-style consumers.
- Important symbols/configuration: `stm32_dfsdm_adc` is the per-instance state; `stm32_dfsdm_compute_osrs()` derives filter/integrator oversampling and shift parameters; `stm32_dfsdm_start_conv()/stop_conv()` orchestrate channel/filter programming; `stm32_dfsdm_adc_dma_start()` sets cyclic DMA; `stm32_dfsdm_process_data()` strips channel ID bits and rescales samples; DT/fwnode properties include `reg`, `st,filter-order`, `st,filter0-sync`, legacy `st,adc-*` properties, and generic child-node properties like `reg`, `label`, `st,adc-channel-type`, `st,adc-channel-clk-src`.
- Dependencies: built on the shared DFSDM core/header, Linux `regmap`, DMAEngine, IIO core/buffer/trigger APIs, STM32 timer/LPTIM trigger helpers, optional `iio_hw_consumer`, and generic `iio_backend`.
- Integration role: child platform driver matched by `st,stm32-dfsdm-adc` and `st,stm32-dfsdm-dmic`; probe gets the parent DFSDM core via `dev_get_drvdata(dev->parent)`, registers an `iio_dev`, optionally populates audio children, and exports `stm32_dfsdm_get_buff_cb()/release_buff_cb()` for out-of-tree or cross-subsystem consumers.
- Risks: heavy mode matrix means regular/injected/fast/sync/triggered paths are easy to regress; DMA callback bypasses normal IIO trigger semantics for cyclic streaming; `__stm32_dfsdm_read_info_raw()` can enable `hwc` before a later backend-enable failure and return without disabling it; `adc->smask = *scan_mask` assumes a single-word mask; suspend/resume replays only channel config and relies on higher-level buffer re-enable.
- Study notes: the oversampling math is the core of this file; read `stm32_dfsdm_filter_configure()` together with the comment table, then follow `postenable -> dma_start -> start_conv` and the single-shot path `read_raw -> stm32_dfsdm_single_conv`.

## `sources/bpf-next/drivers/iio/adc/stm32-dfsdm-core.c`
- Purpose: shared DFSDM core driver for the STM32 peripheral block. It owns MMIO/regmap setup, clocks/runtime PM, hardware identification, resource sizing, and child-device population.
- Important symbols/configuration: `dfsdm_priv` wraps exported `struct stm32_dfsdm`; `stm32_dfsdm_start_dfsdm()/stop_dfsdm()` refcount global enable and SPI clock-out programming; `stm32_dfsdm_parse_of()` handles base address, clocks, and `spi-max-frequency`; `stm32_dfsdm_probe_identification()` reads `IPIDR/HWCFGR/VERR` when available.
- Dependencies: platform bus, clocks, runtime PM, pinctrl sleep/default states, regmap MMIO backend, OF child population, shared register macros from `stm32-dfsdm.h`.
- Integration role: parent MFD-like driver matched by `st,stm32h7-dfsdm` or `st,stm32mp1-dfsdm`; allocates filter/channel arrays and spawns child ADC/audio devices via `of_platform_populate()`.
- Risks: `n_active_ch` refcount correctness is critical because it gates global power and `CKOUT`; runtime/system suspend logic must stay balanced with `devm_regmap_init_mmio_clk()` and explicit clock prepare/unprepare; child counting vs. hardware-reported filter count is validated only on IPs with identification registers.
- Study notes: this file is mostly lifecycle glue. Read probe/remove and PM callbacks first, then the exported start/stop helpers because the ADC driver relies on them for every conversion path.

## `sources/bpf-next/drivers/iio/adc/stm32-dfsdm.h`
- Purpose: shared register map, bitfield macros, enums, and common structs for the STM32 DFSDM core/ADC drivers.
- Important symbols/configuration: register offset macros for channels, filters, and ID block; `DFSDM_CR1/CR2/FCR/...` field helpers; `enum stm32_dfsdm_sinc_order`; `stm32_dfsdm_filter_osr`, `stm32_dfsdm_filter`, `stm32_dfsdm_channel`, and exported `stm32_dfsdm` container; SPI clock source enum and exported `stm32_dfsdm_start_dfsdm()/stop_dfsdm()`.
- Dependencies: only `linux/bitfield.h`; intended as the ABI-like internal contract between `stm32-dfsdm-core.c` and `stm32-dfsdm-adc.c`.
- Integration role: central hardware description layer. All programming sequences in the C files go through these macros, so mistakes here affect every mode.
- Risks: header has visible macro inconsistencies: `DFSDM_ISR_RCIP(v)` uses `DFSDM_ISR_RCIP` instead of `DFSDM_ISR_RCIP_MASK`, and `DFSDM_ICR_CLRSCDF_CH()` appears to call `DFSDM_ICR_CLRSCDF_MASK(y)` even though that macro is not parameterized. If either path is used later, it is a likely defect.
- Study notes: treat this as the hardware map. Pair it with the ADC/core files to understand which fields are actually exercised versus merely defined.

## `sources/bpf-next/drivers/iio/adc/stmpe-adc.c`
- Purpose: IIO ADC driver for the STMPE811 block, exposing voltage channels plus a temperature channel via completion-driven single conversions.
- Important symbols/configuration: `stmpe_adc` holds the STMPE handle, completion, active channel, and prebuilt channel array; `stmpe_read_voltage()` and `stmpe_read_temp()` kick conversions and wait up to `STMPE_ADC_TIMEOUT`; `stmpe_adc_isr()` reads ADC or temperature data and completes waiters; DT property `st,norequest-mask` suppresses selected voltage channels.
- Dependencies: STMPE MFD core APIs (`stmpe_reg_*`, `stmpe_enable`, `stmpe811_adc_common_init`), platform IRQs named `STMPE_ADC` and optionally `STMPE_TEMP_SENS`, IIO direct mode.
- Integration role: child of the STMPE MFD; probe builds the IIO channel list from DT, initializes hardware, enables per-channel ADC interrupts, and registers the device.
- Risks: direct register writes generally ignore return values; temperature conversion relies on a threshold interrupt side effect; one shared `info->channel` plus mutex serializes access but makes concurrent reads impossible by design.
- Study notes: the temperature path is not raw sensor code reuse; it converts to milli-Celsius in-driver using a fixed formula. Read ISR and probe together to see how the two IRQ lines map onto one completion mechanism.

## `sources/bpf-next/drivers/iio/adc/sun20i-gpadc-iio.c`
- Purpose: simple GPADC IIO driver for newer Allwinner SoCs (D1/T113/R329) with single-shot reads and optional buffered channel definitions generated from firmware.
- Important symbols/configuration: `sun20i_gpadc_iio` keeps MMIO base, completion, last configured channel, and a mutex; `sun20i_gpadc_adc_read()` programs channel enable and IRQ enable, starts ADC, waits up to 10 ms, and reads `SUN20I_GPADC_CH_DATA(chan)`; scale is fixed at `1800mV / 2^12`.
- Dependencies: raw MMIO `readl/writel`, bus clock, reset control, interrupt, IIO helper `devm_iio_adc_device_alloc_chaninfo_se()` for firmware-described single-ended channels.
- Integration role: standalone platform ADC driver matched by `allwinner,sun20i-d1-gpadc`.
- Risks: no explicit ADC disable after a read; IRQ handler clears all data interrupt bits unconditionally; channel caching (`last_channel`) avoids redundant setup but assumes stable one-request-at-a-time behavior enforced by the mutex.
- Study notes: compact file. The main behavior is “configure channel once, trigger conversion, wait for IRQ, read register”.

## `sources/bpf-next/drivers/iio/adc/sun4i-gpadc-iio.c`
- Purpose: older Allwinner GPADC driver spanning direct ADC channels and thermal-sensor support, with runtime PM/autosuspend to preserve thermal responsiveness.
- Important symbols/configuration: `gpadc_data` describes SoC-specific temperature offset/scale and control bit layout; `sun4i_gpadc_iio` tracks ADC/temp IRQs, ignore flags, regmap, thermal registration, and no-IRQ mode; `sun4i_prepare_for_irq()` switches between ADC and touchscreen/thermal modes; channel tables differ for DT-only thermal-only A33 versus MFD-backed multi-channel variants.
- Dependencies: regmap/MMIO or parent MFD regmap, runtime PM, thermal framework, IIO maps, interrupt framework, optional `CONFIG_THERMAL_OF`.
- Integration role: dual-mode driver. It can probe from DT as a dedicated thermal/ADC block or as an MFD child for older SoCs, and may also register a thermal zone and hwmon map.
- Risks: mode switching requires fixed `mdelay()` delays, so ADC and thermal use interfere with each other; IRQ request flow relies on atomic ignore flags to avoid races during initial disable; runtime suspend must not be overly aggressive or temperature reads stall.
- Study notes: this file is really “ADC plus thermal multiplexer state machine”. Follow `probe_dt` vs `probe_mfd`, then `sun4i_gpadc_read()` and runtime PM callbacks.

## `sources/bpf-next/drivers/iio/adc/ti-adc081c.c`
- Purpose: I2C IIO driver for TI ADC081C/101C/121C single-channel ADCs with direct reads and triggered-buffer capture.
- Important symbols/configuration: `adc081c.bits` selects effective 8/10/12-bit resolution; `adc081c_read_raw()` reads `REG_CONV_RES` via SMBus word-swapped access and right-shifts reserved LSBs; model tables provide channel arrays with scan `shift = 12 - bits`; scale comes from `vref` regulator voltage.
- Dependencies: SMBus word data support, regulator `vref`, IIO triggered-buffer helpers.
- Integration role: one-channel IIO ADC with a timestamp channel for buffered mode; model selection comes from I2C/OF/ACPI match data.
- Risks: triggered buffer handler stores the raw 16-bit register value into `scan.channel` without the same masking/shifting applied by direct reads, so buffered data format intentionally matches scan type only if consumers honor `scan_type.shift`; no explicit locking around the trigger path, relying on I2C core serialization and direct/buffer mutual exclusion.
- Study notes: the entire device family difference is encoded in `bits` and channel metadata. Compare direct-read and trigger handler paths to understand raw-buffer representation.

## `sources/bpf-next/drivers/iio/adc/ti-adc0832.c`
- Purpose: SPI IIO driver for TI ADC0831/0832/0834/0838 8-bit ADC families, supporting single-ended and differential channels plus triggered buffering.
- Important symbols/configuration: `adc0832_adc_conversion()` builds the control word based on `mux_bits`, channel number, and differential mode; static channel tables enumerate both single-ended and differential logical channels; scale is regulator-derived with 8-bit denominator.
- Dependencies: SPI, `vref` regulator, IIO triggered buffers, mutex for serialization.
- Integration role: one driver handles four related chips selected by SPI ID/DT compatible and channel table choice.
- Risks: triggered buffer handler always pushes `sizeof(adc->data)` rather than just populated active-channel bytes, so consumers rely on scan mask/layout and the oversized buffer remaining harmless; ADC0831 special case bypasses control-word logic entirely.
- Study notes: read the command-word construction carefully; it is the main protocol-specific content here.

## `sources/bpf-next/drivers/iio/adc/ti-adc084s021.c`
- Purpose: SPI IIO driver for TI ADC084S021, with direct reads and multi-channel triggered-buffer acquisition.
- Important symbols/configuration: prebuilt `spi_message`/`spi_transfer`; `adc084s021_adc_conversion()` performs one SPI transaction and discards the first returned word; channel scan type is 8 real bits stored in 16-bit big-endian words with shift 4; `buffer_preenable()` fills `tx_buf` with active channel selectors and resizes transfer length.
- Dependencies: SPI, `vref` regulator, IIO triggered buffer setup with custom pre/post enable.
- Integration role: 4-channel ADC driver where buffered mode reads all active channels in one transfer and direct mode powers the reference on-demand.
- Risks: direct-read path toggles regulator around each read, while buffered mode leaves it enabled for the buffer lifetime; scale returns `IIO_VAL_INT` as millivolts only, unlike the more common fractional-log2 style.
- Study notes: the discard-first-word behavior is central to both direct and buffered reads; the buffer preenable/postdisable pair explains the transaction length changes.

## `sources/bpf-next/drivers/iio/adc/ti-adc108s102.c`
- Purpose: SPI IIO driver for TI ADC108S102/ADC128S102, with single-channel direct reads and multi-channel triggered buffering.
- Important symbols/configuration: 12-bit command/response packing via `ADC108S102_CMD()` and `ADC108S102_RES_DATA()`; `adc108s102_update_scan_mode()` populates `tx_buf` for enabled channels plus a dummy trailing command; scale uses `va_millivolt` and `realbits`.
- Dependencies: SPI, optional `vref` regulator for DT, ACPI fallback to a hard-coded 5000 mV reference, IIO triggered-buffer helpers.
- Integration role: 8-channel converter driver that treats both chip variants as 12-bit storage, with ADC108S102 simply returning zeroed low bits.
- Risks: ACPI path bakes in platform-specific 5 V reference assumptions; buffered mode depends on the “one dummy response first” pipeline and uses `_unaligned` push helper to cope with packed scan data length.
- Study notes: the scan-mode update is the key function. It converts IIO active-scan state directly into an SPI command pipeline.

## `sources/bpf-next/drivers/iio/adc/ti-adc12138.c`
- Purpose: SPI IIO driver for TI ADC12130/12132/12138 signed 13-bit ADC family, using an end-of-conversion IRQ and optional triggered buffering.
- Important symbols/configuration: mode programming commands for auto-calibration, status read, and acquisition time; `adc12138_mode_programming()` rewrites mode bits for smaller family members; `adc12138_adc_conversion()` starts a conversion, waits for EOC completion, then reads data; `ti,acquisition-time` property selects one of 6/10/18/34 clock periods.
- Dependencies: SPI, conversion clock, required EOC IRQ, positive and optional negative reference regulators, IIO triggered buffer.
- Integration role: family driver with different channel tables for 2-channel and 8-channel variants, including differential logical channels.
- Risks: initialization depends on auto-calibration finishing promptly; buffer handler pipelines conversions one channel ahead and is easy to misunderstand; regulators are manually enabled/disabled rather than devm-managed action helpers after init.
- Study notes: study the command pipelining: “start current conversion while reading previous result” is used both in direct and buffered paths.

## `sources/bpf-next/drivers/iio/adc/ti-adc128s052.c`
- Purpose: SPI IIO driver for TI ADC128S052/ADC122S021/ADC124S021 and related Rohm BD7910x parts, exposing simple single-ended channels only.
- Important symbols/configuration: `adc128_configuration` maps compatibles to channel count, reference-supply name, and extra regulators; `adc128_adc_conversion()` does a write-then-read SPI sequence under mutex; scale is fixed to `vref_mv / 2^12`.
- Dependencies: SPI, regulator framework, C cleanup `guard(mutex)` helper, device-match data from OF/SPI/ACPI.
- Integration role: compact generic driver for several protocol-compatible parts differing mostly in channel count and power-rail naming.
- Risks: always assumes 12-bit returned data regardless of part naming, which is correct for listed compatibles but worth keeping in mind; no buffered mode or triggers, so throughput/integration is intentionally minimal.
- Study notes: most of the file is configuration tables. The actual protocol logic is very small.

## `sources/bpf-next/drivers/iio/adc/ti-adc161s626.c`
- Purpose: SPI IIO driver for TI ADC141S626 and ADC161S626 single-channel differential ADCs, with direct reads and triggered-buffer capture.
- Important symbols/configuration: `ti_adc_data.read_size` and `shift` encode protocol difference between 14-bit and 16-bit parts; `ti_adc_read_measurement()` reads 2 or 3 bytes and sign-extends; scale comes from `vdda` regulator, offset is half-scale.
- Dependencies: SPI, `vdda` regulator, IIO triggered buffers.
- Integration role: thin family driver where match data only selects channel table and wire-format decoding.
- Risks: driver name is generic while `indio_dev->name` is fixed to `ti-adc161s626`, not the per-part ID string; buffered path uses a stack `s16` sample, so only one conversion channel is supported, which matches hardware.
- Study notes: this is a good example of encoding protocol width differences in per-device metadata instead of branching throughout the file.

## `sources/bpf-next/drivers/iio/adc/ti-ads1015.c`
- Purpose: full-featured I2C IIO driver for ADS1015/ADS1115/TLA2024, supporting direct reads, one-hot buffered reads, comparator-backed threshold events, per-channel PGA/data-rate configuration, and runtime PM.
- Important symbols/configuration: chip tables define channel layouts, scale lists, data-rate lists, and comparator support; `ads1015_get_adc_result()` rewrites config register fields, waits conversion time when config changes, and reads conversion register; `channel_data[]` stores per-channel PGA and data-rate; `thresh_data[]` and comparator helpers implement IIO events; child firmware nodes may set `ti,gain` and `ti,datarate`.
- Dependencies: I2C regmap, runtime PM/autosuspend, IIO triggered buffer, IIO events, optional IRQ for ALERT/RDY comparator signaling.
- Integration role: one driver covers three related chips, with `tla2024` using a restricted writable-regmap table because comparator/threshold registers are unavailable.
- Risks: only one event channel can be active at a time; direct reads are blocked while another event channel owns the comparator; continuous-conversion plus `conv_invalid` timing logic is subtle and easy to break; buffer mode requires one-hot scan masks.
- Study notes: the most important pieces are `ads1015_get_adc_result()`, event enable/disable paths, and the PM transition between continuous and single-shot modes.

## `sources/bpf-next/drivers/iio/adc/ti-ads1018.c`
- Purpose: SPI IIO driver for TI ADS1018/ADS1118 with one-shot direct reads, optional DRDY-backed own trigger, buffered one-hot continuous conversion, and a temperature channel.
- Important symbols/configuration: `ads1018_chip_info` carries channel tables, data-rate tables, PGA-to-gain mappings, and temperature scale; `ads1018_single_shot()` writes config, waits a calculated delay, then reads conversion; trigger support locks the SPI bus and holds CS asserted so the DRDY/MISO multiplexed line stays valid; per-channel writable state is `chan_data[].pga_mode` and `.data_rate_mode`.
- Dependencies: SPI, optional `drdy` GPIO/IRQ or `spi->irq`, IIO trigger + triggered buffer, big-endian sample handling.
- Integration role: newer driver designed around the ADS1018/1118 protocol quirks, especially DRDY sharing a pin with SPI signaling.
- Risks: buffered mode is one-hot only; CS-hold/SPI-bus-lock sequencing is delicate; direct reads always use the maximum hardware data rate for delay calculation rather than the configured per-channel rate, which is intentional for latency but worth noting; the file contains duplicate static channel-array names for ADS1018 vs ADS1118, so symbol naming must stay distinct in source or compile will fail if not already corrected upstream.
- Study notes: focus on `ads1018_trigger_setup()`, `ads1018_set_trigger_state()`, and `ads1018_single_shot()`; those explain why this driver is more complex than the other small TI SPI ADC drivers.

## `sources/bpf-next/drivers/iio/adc/ti-ads1100.c`
- Purpose: I2C IIO driver for ADS1100/ADS1000 single-channel ADCs with runtime-PM-managed continuous mode, configurable gain, and optional data-rate selection.
- Important symbols/configuration: one-byte config register fields `SC`, `DR`, and `PGA`; `ads1100_setup()` probes capability by writing continuous mode and reading back DR bits; `supports_data_rate` distinguishes ADS1100 from ADS1000; `ads1100_get_adc_result()` left-shifts samples to normalize varying effective resolution.
- Dependencies: I2C, `vdd` regulator, runtime PM autosuspend, mutex-protected direct reads.
- Integration role: simple single-channel driver that keeps a cached config byte and powers the analog rail down during runtime suspend.
- Risks: scale-setting math depends on current regulator voltage and integer rounding; runtime resume assumes rewriting the mode bit is enough to restore config after power loss; `read_raw` uses `chan->address` even though the static channel does not explicitly set one, so it relies on zero initialization.
- Study notes: the interesting part is the capability probe in `ads1100_setup()` and the normalization of lower-resolution modes into a signed 16-bit result space.

## `sources/bpf-next/drivers/iio/adc/ti-ads1119.c`
- Purpose: I2C IIO driver for ADS1119 with per-channel mux/gain/data-rate configuration, direct reads, offset calibration by shorted-input conversion, optional IRQ/triggered-buffer support, and runtime PM power-down.
- Important symbols/configuration: config register fields for mux/gain/data-rate/reference/conversion mode; `ads1119_channel_config` stores logical channel settings; channels are allocated from child firmware nodes using `single-channel` or `diff-channels`; `ads1119_single_conversion()` configures channel, sends `START_SYNC`, waits for DRDY via IRQ or polling, and reads `RDATA`.
- Dependencies: I2C SMBus byte/word ops, two supply rails (`avdd`, `dvdd`), optional external `vref`, optional reset GPIO, runtime PM, optional IRQ-backed IIO trigger.
- Integration role: configurable standalone ADC driver that builds its channel map from firmware rather than hard-coded tables.
- Risks: driver only supports a subset of differential mux combinations (`0-1`, `1-2`, `2-3`); buffered mode is one-hot only; cached config must stay coherent with manual debugfs writes; IRQ mode and polling mode have separate readiness paths that both need maintenance.
- Study notes: read `ads1119_alloc_and_config_channels()` first to understand how logical IIO channels map to hardware mux modes, then follow direct vs buffered conversion flows.

## `sources/bpf-next/drivers/iio/adc/ti-ads124s08.c`
- Purpose: SPI IIO driver for TI ADS124S06/ADS124S08 family, exposing raw voltage channels with direct and triggered-buffer acquisition.
- Important symbols/configuration: command/register constants for reset/start/stop/read; chip table distinguishes 6-channel vs 12-channel parts; `ads124s_write_reg()` programs `INPUT_MUX`; `ads124s_read()` issues `RDATA` with a two-transfer SPI sequence and returns a 24-bit big-endian conversion; optional reset GPIO is supported.
- Dependencies: SPI, optional reset GPIO, IIO triggered buffer.
- Integration role: straightforward family driver selected by SPI ID / OF compatible, with no scale/offset sysfs ABI yet and only raw sampling exported.
- Risks: channel scan type declares `realbits=32`/`storagebits=32` while hardware read path returns a 24-bit value without explicit sign extension or scaling; trigger handler does not lock around per-channel reconfiguration/read sequences; no wait for DRDY/EOC is visible, so successful reads assume the device/protocol timing is already satisfied by command sequencing.
- Study notes: this file is relatively incomplete compared with other ADC drivers. The main things to inspect are the SPI read transaction and the absence of scale/ready-state handling.
