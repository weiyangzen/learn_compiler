## `sources/bpf-next/drivers/iio/adc/max11410.c`
- Purpose: SPI IIO driver for the Analog Devices/Maxim MAX11410 24-bit ADC, supporting per-channel mux/reference/PGA configuration, direct reads, triggered buffered capture, self-calibration, and custom sysfs filter controls.
- Important symbols/config: `struct max11410_state` owns SPI/regmap/regulators/IRQ state and scan buffer; `struct max11410_channel_config` stores FW-derived per-channel settings; `max11410_sampling_rates` and `max11410_sampling_len` define sample-frequency tables by filter mode; `MAX11410_REG_*`/bit masks encode the wire protocol; `max11410_attribute_group` exposes notch filter sysfs knobs.
- Dependencies: SPI + regmap, regulator framework for `avdd`/`vref*p`/`vref*n`, firmware child nodes for channel definitions (`reg`, `diff-channels`, `adi,reference`, `adi,input-mode`, settling/buffer/bipolar flags), IIO direct mode, triggered buffer, optional IRQ-backed trigger path.
- Integration role: `probe()` enables regulators, parses channel FW nodes, optionally configures a GPIO interrupt pin as `INTRB`, forces little-endian output format, installs triggered buffer/trigger/IRQ, runs `max11410_self_calibrate()`, then registers an IIO device.
- Risks: channel config is mutable in RAM and only pushed before conversion, so scale writes change cached gain without immediate hardware programming; `read_raw()`/buffer mode assume one-hot scans only; `max11410_get_scale()` does not check negative regulator voltages/errors from `regulator_get_voltage()`; calibration temporarily stomps filter/PGA state and restores fixed defaults rather than prior settings.
- Study notes: useful entry points are `max11410_parse_channels()`, `max11410_configure_channel()`, `max11410_sample()`, and `max11410_self_calibrate()`; the sysfs filter API is custom and not tied to standard IIO per-channel attrs.

## `sources/bpf-next/drivers/iio/adc/max1241.c`
- Purpose: minimal SPI IIO driver for the MAX1241 low-power 12-bit ADC with optional shutdown GPIO for low-power single-shot conversions.
- Important symbols/config: `struct max1241` holds SPI device, mutex, `vref`, optional `shutdown` GPIO, and aligned 16-bit RX storage; `max1241_read()` encodes the two-transfer conversion sequence; one IIO voltage channel exposes `RAW` and `SCALE`.
- Dependencies: SPI synchronous transfers, regulator supplies `vdd` and `vref`, optional `shutdown` GPIO from firmware, direct-mode IIO only.
- Integration role: `probe()` enables `vdd`, fetches/enables `vref`, registers a cleanup action, acquires optional shutdown GPIO, and registers a single-channel IIO device named from the SPI ID.
- Risks: raw decode assumes the device’s fixed bit packing `((be16 >> 3) & 0xfff)`; there is no buffered/triggered mode, no explicit settling/error recovery around GPIO toggling, and all conversions serialize on a mutex.
- Study notes: this file is a good example of a very small IIO ADC driver: conversion start via CS timing, raw decode, and scale from regulator voltage.

## `sources/bpf-next/drivers/iio/adc/max1363.c`
- Purpose: large shared I2C IIO driver for many Maxim ADC families (`max1361/max1364`, `max103x`, `max113x`, `max123x`, `max116xx`), covering direct reads, buffered scan modes, and monitor/threshold event mode on supported parts.
- Important symbols/config: `max1363_mode_table` is the core abstraction mapping hardware config bytes to legal channel masks; `enum max1363_modes` and chip-specific `mode_list`s constrain available scan masks per SKU; `max1363_chip_info_tbl[]` binds bits/vref/channels/info callbacks by model; `struct max1363_state` caches setup/config bytes, thresholds, monitor state, vref, transport callbacks, and scan buffer.
- Dependencies: I2C or SMBus-byte fallback (8-bit parts only), optional `vref` regulator with internal-reference fallback, IIO direct mode + triggered buffer + optional event IRQ, OF/I2C match tables for many compatibles.
- Integration role: `probe()` selects transport ops, reads vref or internal reference, allocates available scan masks from the mode list, performs `max1363_initial_setup()`, installs triggered buffer, optionally wires IRQ to `max1363_event_handler()`, and registers the IIO device using model-specific channel tables and info ops.
- Risks: mode handling is subtle and tightly coupled to channel `address` values and `max1363_mode_table` ordering; monitor mode and buffered mode are explicitly incompatible; some comments note partially implemented monitor semantics; event mask combination rules are restrictive and enforced by `__max1363_check_event_mask()`.
- Study notes: start with `max1363_match_mode()`, `max1363_read_single_chan()`, `max1363_update_scan_mode()`, and `max1363_monitor_mode_update()`. The macro-generated channel tables and chip-info table are the main structure, not the probe path.

## `sources/bpf-next/drivers/iio/adc/max14001.c`
- Purpose: SPI/regmap-backed IIO driver for MAX14001/MAX14002 10-bit ADCs using an unusual LSB-first 16-bit command/data protocol and verification registers for memory-validation fault handling.
- Important symbols/config: `max14001_read()`/`max14001_write()` implement bit-reversed SPI framing unless the controller advertises `SPI_LSB_FIRST`; `max14001_write_single_reg()` wraps writes with the `WEN` unlock/lock sequence; `max14001_disable_mv_fault()` mirrors register contents into verification registers to clear the MV fault.
- Dependencies: SPI, custom regmap bus ops (`reg_read`/`reg_write`), regulators `vdd`, `vddl`, optional `refin`, direct-mode IIO, debugfs register access.
- Integration role: `probe()` allocates an IIO device, initializes custom regmap, enables supplies, resolves external vs internal reference (`1250 mV` fallback), optionally sets `CFG.EXRF`, clears MV fault through verification writes, then registers a single voltage channel.
- Risks: the driver depends on controller support or software bit-reversal for every transfer; write access is stateful through `WEN`; scale assumes 10-bit conversion and reference in mV only; no buffering/interrupt support is present.
- Study notes: the regmap layer is the important design choice here; `max14001_regmap_config` defines readable/writable ranges and keeps higher-level IIO code simple.

## `sources/bpf-next/drivers/iio/adc/max34408.c`
- Purpose: simple I2C/regmap IIO current-monitor driver for MAX34408/MAX34409, exposing raw ADC codes and current scale derived from per-channel shunt resistor values.
- Important symbols/config: model split is via `max34408_adc_model_data` with 2-channel vs 4-channel tables; `max34408_read_adc_avg()` temporarily forces default averaging (`MAX34408_DEFAULT_AVG`) around each read; channel nodes may provide `maxim,rsense-val-micro-ohms`.
- Dependencies: I2C regmap, firmware child nodes for shunt resistor values, direct-mode IIO only.
- Integration role: `probe()` picks model data from match table, initializes regmap, reads child-node shunt values into `input_rsense[]`, disables ALERT/averaging in the control register, and registers current channels.
- Risks: no fallback initializes `input_rsense[]` to `MAX34408_DEFAULT_RSENSE`, so absent child properties can leave zeroed resistances and scale division-by-zero risk; raw reads rewrite the control register on every access; TODOs note missing alert/overcurrent/shutdown-delay support.
- Study notes: this driver is very small; the only real behavior is “read averaged 8-bit code, convert using Rsense.”

## `sources/bpf-next/drivers/iio/adc/max77541-adc.c`
- Purpose: platform IIO child driver exposing ADC channels from the MAX77541 PMIC via the parent MFD regmap.
- Important symbols/config: channel enum distinguishes `VSYS`, `VOUT1`, `VOUT2`, and `TEMP`; `max77541_adc_scale()` derives VOUT scale from `MAX77541_REG_M2_CFG1` range bits, while temperature uses fixed `1725` scale and an offset based on absolute zero.
- Dependencies: platform device under `mfd/max77541`, parent regmap from `dev_get_regmap()`, direct-mode IIO only.
- Integration role: `probe()` allocates a small IIO device whose private data is just a `struct regmap *`, binds fixed channel descriptors, and registers the device.
- Risks: VOUT1/VOUT2 both read `MAX77541_REG_M2_CFG1`, so behavior assumes a shared range config; no null-check on parent regmap; only raw/scale/offset are provided, with no buffering or event support.
- Study notes: this is a straightforward MFD child pattern; nearly all device-specific meaning lives in scale decoding rather than transport code.

## `sources/bpf-next/drivers/iio/adc/max9611.c`
- Purpose: I2C IIO driver for MAX9611/MAX9612 high-side current-sense amplifier + ADC, exposing temperature, common-mode input voltage, processed sense voltage/current/power, and shunt-resistor sysfs attributes.
- Important symbols/config: `max9611_mux_conf` maps measurement modes to mux values/registers; `max9611_gain_conf` stores CSA LSB/offset per gain; `max9611_read_single()` serializes mux programming + conversion delay + word read; `max9611_read_csa_voltage()` auto-tries 1x/4x/8x gain until a nonzero reading appears.
- Dependencies: SMBus write-byte + read-word-swapped support, required `shunt-resistor-micro-ohms` device property, direct-mode IIO, custom sysfs attrs for shunt value display.
- Integration role: `probe()` reads the shunt property, initializes the device through `max9611_init()` (communication sanity check, mux/control reset), sets channels/info/name, and registers the IIO device.
- Risks: processed current/power math is sensitive to fixed-point overflow/units; negative/error returns from lower helpers are often collapsed to `-EINVAL`; the adaptive-gain algorithm treats zero as unusable and may mask legitimate near-zero measurements.
- Study notes: this file is centered on unit conversions rather than generic raw-scale IIO patterns; follow `max9611_read_raw()` per channel address for behavior.

## `sources/bpf-next/drivers/iio/adc/mcp320x.c`
- Purpose: shared SPI IIO driver for multiple Microchip ADC families from MCP300x/MCP320x/MCP3301 through MCP355x, covering different resolutions and wire formats under one implementation.
- Important symbols/config: `mcp320x_chip_infos[]` binds channels/resolution/conversion time by device; `mcp320x_channel_to_tx_data()` builds selection frames for multiplexed parts; `mcp320x_adc_conversion()` contains all per-family decode logic, including signed MCP3301 and special overrange handling for MCP355x 22-bit parts.
- Dependencies: SPI, `vref` regulator, direct-mode IIO only. MCP355x parts also use a dedicated CS-pulse conversion-start message and sleep for `conv_time`.
- Integration role: `probe()` selects chip info by SPI ID, prepares SPI messages/transfers, performs a special double-conversion wake/reset sequence for MCP355x devices, enables `vref`, and registers the IIO device.
- Risks: one driver spans many framing/bit-layout variants, so `device_index` drives a lot of implicit behavior; MCP355x handling depends on SPI mode (`SPI_CPOL`) for data-ready bit stripping; no buffered mode or per-device validation beyond ID tables.
- Study notes: `mcp320x_adc_conversion()` is the key function. Channel tables encode single-ended plus differential views; scale is always regulator voltage over `2^resolution`.

## `sources/bpf-next/drivers/iio/adc/mcp3422.c`
- Purpose: I2C IIO driver for the MCP3421/2/3/4/5/6/7/8 delta-sigma ADC family, supporting per-channel PGA gain, sample rate selection, and raw signed conversion reads.
- Important symbols/config: `adc->config` caches the device config byte; `mcp3422_scales`, `mcp3422_read_times`, `mcp3422_sample_rates`, and `mcp3422_sign_extend` capture the family’s rate-dependent behavior; `adc->pga[]` stores gain per logical channel.
- Dependencies: plain I2C master send/recv, direct-mode IIO, static sysfs attrs for available sample rates and scales.
- Integration role: `probe()` checks I2C capability, selects channel table by ID, initializes a meaningful default config (continuous, channel 0, PGA1, 240 SPS), and registers the IIO device.
- Risks: `write_raw_get_fmt()` advertises `IIO_VAL_INT_PLUS_MICRO` for sample frequency although writes only inspect `val1`; read path trusts device config returned in data stream but does not use it to refresh local state; no explicit single-shot conversion management.
- Study notes: channel switching in `mcp3422_read_channel()` rewrites both channel and stored per-channel PGA, then sleeps for a fixed conversion time before reading.

## `sources/bpf-next/drivers/iio/adc/mcp3564.c`
- Purpose: SPI IIO driver for Microchip MCP346x/MCP356x and `R` variants, exposing firmware-defined differential/single-ended channels plus synthetic burnout-current and temperature channels, with programmable oversampling, gain, calibration, and some custom sysfs/IIO enum controls.
- Important symbols/config: `struct mcp3564_state` caches chip identity, vref, hardware address, oversampling, gain, calibration, burnout mode, auto-zeroing state, and per-channel labels; `mcp3564_chip_infos_tbl[]` supplies name/resolution/channel-count/vref capability; `mcp3564_config()` performs identification, reference selection, reset, default register programming, and channel parsing from FW children.
- Dependencies: SPI, optional `vref` regulator with internal-vref fallback on `R` parts, firmware child nodes (`reg` or `diff-channels`, optional `label`), direct-mode IIO only; custom sysfs attrs for auto-zeroing, IIO enum for boost current.
- Integration role: `probe()` allocates state, calls `mcp3564_config()`, fills precomputed scale tables, chooses `iio_info` variant depending on internal-vref attribute support, and registers the device.
- Risks: channel count is bounded against a precomputed combinatorial maximum, but channel semantics depend entirely on FW child definitions; `write_raw()` oversampling path writes `adc->oversampling` instead of the newly chosen `tmp` into the register field, which looks suspicious; raw read errors are flattened to `-EINVAL` in several places.
- Study notes: study `mcp3564_parse_fw_children()`, `mcp3564_config()`, and `mcp3564_read_single_value()`. This driver mixes hardware discovery, configuration policy, and IIO-facing controls more than most smaller ADC drivers.

## `sources/bpf-next/drivers/iio/adc/mcp3911.c`
- Purpose: SPI IIO driver family for MCP3910/3911/3912/3913/3914/3918/3919 multi-channel analog front ends, supporting raw/offset/scale/oversampling control and optional triggered buffered capture via data-ready IRQ.
- Important symbols/config: `struct mcp3911_chip_info` abstracts per-family register layout operations (`config`, `get/set_osr`, `get/set_offset`, `set_scale`, `get_raw`); `mcp3911_scale_table` is computed from reference voltage and gain; `mcp3911_trigger_handler()` bulk-reads channel registers and pushes active-scan data with timestamp.
- Dependencies: SPI, optional `vref` regulator with internal `1.2 V` fallback, optional external clock, optional reset GPIO, optional IRQ for trigger, IIO direct mode + triggered buffer + trigger.
- Integration role: `probe()` resolves chip info from match data, enables/regains reference and optional clock, reads `microchip,device-addr`/`device-addr`, optionally toggles reset GPIO, runs chip-specific config, computes scale table, registers optional trigger/IRQ, sets up triggered buffer, and registers the IIO device.
- Risks: mixed MCP3910 vs MCP3911 register models require careful chip-info dispatch; the probe path re-applies gain resets after chip-specific config; buffered reads assume contiguous channel register layout and 24-bit samples for all channels; global `mcp3911_scale_table` is shared across instances and recalculated per probe.
- Study notes: the chip-info vtable is the core design. Compare `mcp3910_config()` vs `mcp3911_config()` to understand family register differences.

## `sources/bpf-next/drivers/iio/adc/men_z188_adc.c`
- Purpose: simple MCB-bus IIO ADC driver for the MEN 16z188 core, exposing eight voltage channels as raw reads from MMIO registers.
- Important symbols/config: `men_z188_config_channels()` sets auto mode and forces voltage mode on all channels; `ADC_DATA()` and `ADC_OVR()` decode the 16-bit channel register; `struct z188_adc` only stores mapped resource/base.
- Dependencies: MCB subsystem, MMIO, basic non-devm IIO registration.
- Integration role: `probe()` allocates IIO state, requests and maps MCB memory, configures channels, registers the IIO device, and stores the device pointer; `remove()` unregisters, unmaps, and releases memory.
- Risks: minimal error handling and no scale info; manual `ioremap`/`iounmap` and `iio_device_register`/`unregister` lifecycle instead of devm; channel configuration loop uses `readl(addr + i)`/`writel(addr + i)` which is byte-stepped and notable to review carefully.
- Study notes: this is a legacy-style bus driver, useful mainly for MMIO/IIO skeleton understanding rather than advanced ADC behavior.

## `sources/bpf-next/drivers/iio/adc/meson_saradc.c`
- Purpose: platform IIO driver for Amlogic Meson SAR ADC blocks across multiple SoC generations, handling clocks, regulators, optional BL30 firmware arbitration, calibration, internal mux channels, and optional temperature sensor support.
- Important symbols/config: `struct meson_sar_adc_param` captures SoC-specific register model, resolution, clock rate, temperature conversion constants, and hardware quirks; `struct meson_sar_adc_priv` keeps regmaps/clocks/completion/calibration/temp-trim state and current CH7 mux; `meson_sar_adc_get_sample()` is the main synchronized sample path.
- Dependencies: MMIO regmap, IRQ/completion, regulator `vref`, several clocks (`clkin`, `core`, optional `adc_clk`/`adc_sel` or internally registered divider/gate clocks), nvmem cell `temperature_calib`, optional syscon `amlogic,hhi-sysctrl`, firmware-compatible match data.
- Integration role: `probe()` selects SoC params from OF match, maps registers, requests IRQ, resolves clocks and regulator, optionally loads temperature calibration, chooses channel table with or without temp sensor, initializes hardware, enables the ADC, performs CH7-based calibration (`calibscale`/`calibbias`), and registers the IIO device; suspend/resume disable/reenable hardware.
- Risks: behavior is heavily SoC-specific and partly reverse-engineered (`undocumented`, `workaround`, BL30 coordination); calibration depends on internal CH7 mux voltage ladders; BL30 shared-access logic can fail/timeout; many register writes encode undocumented requirements.
- Study notes: start with `meson_sar_adc_param` variants, then `meson_sar_adc_init()`, `meson_sar_adc_hw_enable()`, and `meson_sar_adc_calib()`. This file is more of a hardware bring-up driver than a simple ADC readout wrapper.
