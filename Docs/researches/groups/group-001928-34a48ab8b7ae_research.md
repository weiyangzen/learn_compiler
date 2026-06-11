## `sources/bpf-next/drivers/iio/adc/ad7476.c`
- Purpose: generic IIO SPI driver for a wide family of single-channel SAR ADCs (AD74xx, AD72xx, AD7091, ADS786x, TI ADCx1xS, LTC2314, BD79105), using per-chip `ad7476_chip_info`.
- Important symbols: `ad7476_chip_info` selects channel layout, internal/reference supplies, optional `reset`, and conversion hooks; `ad7476_state` owns SPI transfer state, optional `convst_gpio`, computed `scale_mv`, and DMA-aligned sample buffer.
- Data path: `ad7476_scan_direct()` does a synchronous SPI read for direct mode; `ad7476_trigger_handler()` runs the same transfer in triggered-buffer mode and appends a software timestamp.
- Configuration model: per-chip channel macros (`ADC081S_CHAN`, `AD7476_CHAN`, `AD7940_CHAN`, `AD7091R_CHAN`, `ADS786X_CHAN`) encode bit-width and alignment differences; probe resolves `vcc`, optional `vref`/`vdrive`, optional `adi,conversion-start` GPIO, and registers a triggered buffer.
- Dependencies/integration: standard SPI, regulator, GPIO, and IIO triggered-buffer APIs only; no regmap or bus abstraction.
- Risks/study notes: direct raw reads are only exposed when the channel spec already has `IIO_CHAN_INFO_RAW`, except probe forcibly enables raw if `convst_gpio` exists; conversion timing correctness depends entirely on chip-specific pre/post hooks and GPIO pulse delays.

## `sources/bpf-next/drivers/iio/adc/ad7606.c`
- Purpose: common core for the AD7605/06/06B/06C/07/08/09/7616 family, shared by SPI and parallel front-ends via `ad7606_bus_ops`.
- Important symbols: exported `ad7606_chip_info` instances describe channel count, resolution, oversampling tables, scale setup, software-mode support, calibration support, and offload storage width; `ad7606_probe()` wires supplies, GPIOs/PWM, triggers, backend/offload hooks, and channel descriptors.
- Data/control path: `ad7606_read_samples()` delegates to bus `read_block`; direct raw mode toggles `CONVST`, waits for BUSY completion or delay, then extracts/sign-extends per-channel samples; buffer mode uses BUSY IRQ -> IIO trigger -> `ad7606_trigger_handler()`.
- Configuration surface: supports hardware and software range selection, oversampling, PWM-based sampling frequency, per-channel calibration offset/phase, optional backend mode, and optional SPI offload mode; multiple `iio_info` variants expose only the controls supported by the detected wiring/mode.
- Dependencies/integration: tightly coupled to `ad7606.h` macros/structs and bus ops, plus regulators, GPIO arrays, PWM, completions, IIO triggers/buffers/backend.
- Visible risks: `ad7606_scan_direct()` unconditionally calls `gpiod_set_value(st->gpio_convst, 0)` on exit even when `gpio_convst` may be absent and PWM is used; PM callbacks gate on `gpio_standby` but then touch `gpio_range` without checking it; resume sets `gpio_standby` to `1` again rather than obviously deasserting it; `ad7606_probe()` calls `st->chip_info->sw_setup_cb(indio_dev)` whenever `offload_en` is true, even for chip infos with no software-setup callback.
- Study notes: this file is the architectural center; bus-specific files are thin adapters around `read_block`, reg access, backend setup, and offload setup.

## `sources/bpf-next/drivers/iio/adc/ad7606.h`
- Purpose: shared ABI/header for the AD7606 family core plus bus adapters.
- Important symbols: register and bitfield macros for AD7616 and AD7606B/C register programming; `ad7606_chip_info`, `ad7606_chan_info`, `ad7606_state`, `ad7606_bus_ops`, and `ad7606_bus_info`.
- Integration role: defines the contract between the generic core and SPI/parallel implementations: bulk sample reads, register access, software-mode setup, backend setup, offload setup, scan-mode updates, and command encoding.
- Buffer/tooling relevance: `ad7606_state.data` fixes DMA-aligned layout for 16-bit and 32-bit sample paths plus timestamp; `d16[2]` is the SPI register I/O scratch buffer used by the SPI frontend.
- Dependencies: relies on IIO core types, PWM, GPIO descriptors, completions, mutexes, and bus-specific private data.
- Study notes: the header makes clear the split between “chip capabilities” and “bus transport”; most runtime behavior in `ad7606.c` is data-driven from these structs.

## `sources/bpf-next/drivers/iio/adc/ad7606_bus_iface.h`
- Purpose: minimal platform-data interface for backend-backed parallel register access.
- Important symbols: `ad7606_platform_data` with `bus_reg_read()` and `bus_reg_write()` callbacks operating on an `iio_backend`.
- Integration role: used by the parallel/backend path to bridge core register operations into board/platform-specific backend register transactions.
- Dependencies: only forward-declares `struct iio_backend`; no code.
- Risks/study notes: this is legacy-style platform data, so users of the backend parallel path must provide these callbacks correctly or the reg access path in `ad7606_par.c` has nothing to call.

## `sources/bpf-next/drivers/iio/adc/ad7606_par.c`
- Purpose: platform/parallel-bus frontend for the AD7606 core, with two data paths: raw parallel memory reads and backend-driven operation.
- Important symbols: `ad7606_par16_read_block()` and `ad7606_par8_read_block()` read sample words via `insw`/`insb`; `ad7606_bi_bops` adds backend/reg-access hooks; `ad7606_par_probe()` selects backend vs 8-bit vs 16-bit bus ops.
- Integration role: maps platform IDs/OF compatibles to exported `ad7606_chip_info` objects, then delegates the real device bring-up to `ad7606_probe()`.
- Dependencies: `ad7606.h`, `ad7606_bus_iface.h`, IIO backend APIs, platform resources/IRQ, and optional `gpio_frstdata` synchronization checking from the core state.
- Risks/study notes: FRSTDATA handling is the only visible data-alignment recovery mechanism on the raw parallel path; backend register access assumes valid `platform_data` callbacks when backend mode is selected.

## `sources/bpf-next/drivers/iio/adc/ad7606_spi.c`
- Purpose: SPI frontend for the AD7606 core, including normal SPI reads, register I/O for software-mode parts, and SPI-offload DMA streaming.
- Important symbols: bus-specific `read_block` implementations for 16-, 14-, and 18-bit transfer widths; `ad7606_spi_reg_read/write()`; command encoders `ad7616_spi_rd_wr_cmd()` and `ad7606b_spi_rd_wr_cmd()`; offload setup in `ad7606_spi_offload_probe()`.
- Integration role: packages each chip as `ad7606_bus_info { chip_info, bops }`, then hands off to `ad7606_probe()`. Offload mode replaces the normal triggered buffer with DMAengine-backed streaming and constrains scan masks to all channels.
- Dependencies: SPI core, SPI offload consumer/provider APIs, DMAengine-backed IIO buffers, dt-binding trigger event IDs, and the core header.
- Visible risks: offload support is advertised for all SPI variants, but the core later assumes `sw_setup_cb` exists when `offload_en` is set; this frontend only provides `sw_mode_config` for parts with register-configurable single-DOUT behavior.
- Study notes: offload mode changes endianness/storage assumptions through `offload_storagebits`; sample extraction logic remains centralized in the core.

## `sources/bpf-next/drivers/iio/adc/ad7625.c`
- Purpose: platform/IIO-backend driver for AD7625/AD7626/AD7960/AD7961 high-speed ADCs driven by two PWMs (`cnv` and `clk_gate`) plus supply/EN-pin configuration.
- Important symbols: `ad7625_chip_info` captures timing, max sample rate, channel format, and feature flags; `ad7625_set_sampling_freq()` derives PWM waveforms from timing constraints and backend clock rate; `ad7625_parse_mode()` and `ad7960_set_mode()` interpret EN GPIO wiring into allowed operating/reference modes.
- Integration role: always uses an IIO backend buffer rather than manually reading samples; the driver’s exposed controls are scale and sampling frequency, while actual data capture is delegated to backend infrastructure.
- Dependencies: clocks, PWMs with waveform APIs, regulators, GPIO descriptors, and `iio_backend`.
- Visible risks: `ad7625_probe()` logs failure from `ad7625_set_sampling_freq()` via `dev_err_probe()` but does not return the error, so probe may continue with invalid/unset timing state.
- Study notes: this driver is mostly power/timing orchestration around an external AXI ADC backend, not an SPI transaction driver.

## `sources/bpf-next/drivers/iio/adc/ad7766.c`
- Purpose: SPI triggered-buffer driver for AD7766/AD7767 sigma-delta ADC variants, differentiated mainly by decimation factor.
- Important symbols: `ad7766_chip_info.decimation_factor`; `ad7766_preenable()/postdisable()` manage supplies, MCLK, and powerdown GPIO; `ad7766_trigger_handler()` performs a fixed 3-byte SPI read and pushes a timestamped sample.
- Configuration/integration: exposes scale from `vref` and sample frequency as `clk_get_rate(mclk) / decimation_factor`; optional device IRQ is wrapped as an IIO trigger.
- Dependencies: SPI, regulators, clock, optional powerdown GPIO, IIO triggered buffers/triggers.
- Risks/study notes: there is no direct raw-read path; acquisition is buffer/trigger oriented. The transfer deliberately stores into `data[1]` because the first byte on the wire is expected to be zero.

## `sources/bpf-next/drivers/iio/adc/ad7768-1.c`
- Purpose: full-featured SPI/regmap driver for AD7768-1 and ADAQ7767/7768/7769 variants, with dynamic filter/OSR/sample-rate control, optional PGA GPIO control, optional GPIO-controller exposure, optional VCM regulator, and SPI offload streaming.
- Important symbols: dual regmaps (`regmap` for 8-bit regs, `regmap24` for 24-bit regs); filter/decimation machinery in `ad7768_configure_dig_fil()`, `ad7768_set_sinc3_dec_rate()`, `ad7768_set_freq()`; dynamic scan types chosen by `ad7768_get_current_scan_type()` based on OSR and offload; PGA handling via `ad7768_set_pga_gain()` and scale table generation in `ad7768_fill_scale_tbl()`.
- Integration role: can run in normal IRQ-triggered SPI mode or SPI-offload DMA mode; also optionally exposes chip GPIOs and a VCM output regulator as child kernel interfaces.
- Dependencies: SPI, SPI offload, regmap, clock, regulator/regulator-dev, GPIO consumer and gpiochip APIs, completions, IIO triggered buffers and DMAengine buffers, dt-binding trigger IDs.
- Risks/study notes: configuration changes always send a sync pulse, either via register write or external GPIO; precision drops from 24 to 16 bits when OSR is 8, and the scan type changes accordingly, so user space must respect the current scan format.

## `sources/bpf-next/drivers/iio/adc/ad7779.c`
- Purpose: SPI/IIO driver for AD7770/AD7771/AD7779 multi-channel sigma-delta ADCs, with CRC-protected register I/O, per-channel calibration registers, optional backend-lane mode, and triggered buffered capture.
- Important symbols: CRC-enabled `ad7779_spi_read/write()`; filter selection enum exposed through IIO ext_info; sample-rate programming in `ad7779_set_sampling_frequency()`; backend lane setup in `ad7779_set_data_lines()`; two channel tables differ only in whether filter selection is user-visible.
- Integration role: non-backend mode uses a local IIO trigger and SPI burst reads for 8 packed channels; backend mode switches channel endianness to CPU and delegates channel enable/disable to `iio_backend`.
- Dependencies: SPI, CRC8 helpers, clock, GPIOs, regulators, optional IIO backend.
- Visible risks: fractional SRC programming in `ad7779_set_sampling_frequency()` writes the fractional component back into `AD7779_REG_SRC_N_MSB/LSB` rather than the defined `AD7779_REG_SRC_IF_MSB/LSB`, which looks like a real register-address bug; the driver hard-limits SPI mode sample rate to 16 kSPS.
- Study notes: backend presence materially changes scan endianness and channel table duplication is used to reflect that.

## `sources/bpf-next/drivers/iio/adc/ad7780.c`
- Purpose: lightweight SPI/ad_sigma_delta driver for AD7170/AD7171 and AD7780/AD7781, with GPIO-controlled powerdown/gain/filter on the AD778x parts.
- Important symbols: `ad7780_chip_info` encodes sample framing and status-pattern validation; `ad7780_postprocess_sample()` validates status bits and updates cached gain/ODR from the returned frame; `ad7780_write_raw()` maps requested scale/sample-rate to gain/filter GPIO states for AD7780/1 only.
- Integration role: relies on the shared `ad_sigma_delta` helper for conversions, buffer setup, and trigger handling rather than open-coding SPI transfers.
- Dependencies: SPI, regulator `avdd`, optional GPIOs, `IIO_AD_SIGMA_DELTA`.
- Visible risks: `write_raw(IIO_CHAN_INFO_SCALE)` depends on `st->int_vref_mv`, but that cache is only populated during a prior scale read, so a write-before-read path can compute gain from zero.
- Study notes: unlike the more complex sigma-delta drivers, there are no device registers here; status bits are embedded in each sample frame.

## `sources/bpf-next/drivers/iio/adc/ad7791.c`
- Purpose: SPI/ad_sigma_delta driver for AD7787/88/89 and AD7790/91, handling small register-set devices with optional filter, buffer, unipolar, and burnout-current modes.
- Important symbols: channel table macros build differential, shorted-input, and AVDD-monitor channels; `ad7791_setup()` seeds mode/filter from optional platform data; `ad7791_read_raw()` derives scale/offset differently for normal vs supply-monitor channels.
- Integration role: uses `ad_sigma_delta` for reset, mode/channel selection, buffer/trigger setup, and single conversions; IIO info selection depends on whether the chip exposes programmable filter rates.
- Dependencies: SPI IRQ is mandatory, `refin` regulator is enabled directly, optional platform data in `linux/platform_data/ad7791.h`.
- Risks/study notes: only sampling frequency is writable at runtime; configuration remains platform-data centric rather than firmware-property driven.

## `sources/bpf-next/drivers/iio/adc/ad7793.c`
- Purpose: SPI/ad_sigma_delta driver family for AD7785, AD7792/93/94/95/96/97/98/99, covering wider channel counts, gain tables, temperature and AVDD-monitor channels, excitation current, and calibration.
- Important symbols: large register/bitfield set for mode/configuration; `ad7793_setup()` performs reset, ID validation, mode/config synthesis from platform data, optional excitation current routing, and per-channel internal calibration via `ad_sd_calibrate_all()`; `scale_avail` is precomputed from `vref_mv`, resolution, polarity, and gain steps.
- Integration role: per-chip `ad7793_chip_info` selects channels, supported flags, IIO info variant, and allowed output data rates; user-space writes can change gain or sample rate and trigger recalibration.
- Dependencies: SPI IRQ is mandatory, heavy reliance on `IIO_AD_SIGMA_DELTA`, and hard requirement for `struct ad7793_platform_data`.
- Risks/study notes: probe refuses to run without platform data, so this driver is not DT/property-oriented in the visible code; scale changes recalibrate all channels, which is correct but expensive and stateful.
  
## `sources/bpf-next/drivers/iio/adc/ad7887.c`
- Purpose: SPI driver for the AD7887 SAR ADC, supporting single-channel operation or dual-channel scan mode selected via platform data.
- Important symbols: `ad7887_chip_info` carries single vs dual channel layouts; probe prebuilds three SPI messages (`CH0`, `CH1`, `CH0_CH1`) with embedded command bytes; `ad7887_ring_preenable()` selects the right message from the active scan mask; `ad7887_trigger_handler()` runs that message and pushes timestamped data.
- Integration role: direct raw reads and triggered-buffer scans both reuse the same preconstructed SPI message set; platform data `en_dual` changes both channel exposure and transfer choreography.
- Dependencies: SPI, optional `vref` regulator, IIO triggered buffer APIs, optional platform data from `linux/platform_data/ad7887.h`.
- Risks/study notes: dual-mode channel 1 setup requires a dummy read to push the channel-selection bit into hardware; scale comes from external `vref` if present, otherwise the built-in 2.5 V reference is assumed.
