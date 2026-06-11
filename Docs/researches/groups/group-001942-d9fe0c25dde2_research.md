## `sources/bpf-next/drivers/iio/dac/ad5504.c`
- SPI IIO driver for AD5504/AD5501 high-voltage DACs; exposes per-channel `raw` writes, shared `scale`, per-channel `powerdown`, and an optional overtemperature IRQ event path.
- Key pieces are `struct ad5504_state`, 16-bit frame helpers `ad5504_spi_write()`/`ad5504_spi_read()`, `AD5504_CHANNEL()` channel template, and `ad5504_probe()` choosing 1 vs 4 channels from `spi_device_id->driver_data`.
- Integration depends on SPI, IIO core, optional `vcc` regulator or platform data `vref_mv`, and optional IRQ; visible risks are no explicit locking around shared SPI buffer/state, `pdata` is dereferenced without a NULL check when no regulator exists, and the required CTRL-followed-by-NOOP sequence ignores the NOOP write result.

## `sources/bpf-next/drivers/iio/dac/ad5592r-base.c`
- Shared AD5592R/AD5593R core: builds IIO channels from firmware child nodes, manages DAC/ADC/GPIO mode muxing for 8 pins, handles scale selection, temperature channel math, and optional GPIO chip registration.
- Important symbols are `ad5592r_set_channel_modes()`, `ad5592r_alloc_channels()`, `ad5592r_write_raw()`/`ad5592r_read_raw()`, `ad5592r_gpio_*()` ops, and firmware properties `reg`, `adi,mode`, `adi,off-state`.
- It integrates transport-specific `ad5592r_rw_ops`, regulators, GPIO subsystem, and fwnode parsing; study risks include scale initialization using `ad5592r_get_vref()` without checking for negative error returns, only minimal readback verification after programming modes, and cached state correctness being critical for GPIO/range behavior.

## `sources/bpf-next/drivers/iio/dac/ad5592r-base.h`
- Shared protocol/state header for the AD5592R/AD5593R family; defines register numbers, control bits, transport callback ABI, and the cached per-device state consumed by both SPI and I2C front-ends.
- Core definitions are `enum ad5592r_registers`, `struct ad5592r_rw_ops`, and `struct ad5592r_state` with cached DAC values, GPIO mode/value bitmaps, scale cache, and DMA-aligned SPI scratch fields.
- Integration role is to stabilize the cross-file contract between `ad5592r-base.c` and the bus-specific drivers; study note: arrays and caches are fixed at 8 channels, so any family extension or transport change must preserve that assumption.

## `sources/bpf-next/drivers/iio/dac/ad5592r.c`
- SPI transport layer for the shared AD5592R core; it only knows how to pack/unpack SPI transactions and then delegates all policy and IIO registration to `ad5592r_probe()`.
- Important functions are `ad5592r_write_dac()`, `ad5592r_read_adc()`, `ad5592r_reg_write()`, `ad5592r_reg_read()`, `ad5592r_gpio_read()`, and the `ad5592r_rw_ops` vtable handed to the base driver.
- Dependencies are SPI plus the exported `IIO_AD5592R` namespace from the base file; study risks are protocol-sequence sensitivity (`read_adc()` needs two NOP reads, `gpio_read()` temporarily rewrites `GPIO_IN_EN`) and the fact that correctness relies on the base layer holding locks around these low-level ops.

## `sources/bpf-next/drivers/iio/dac/ad5593r.c`
- I2C/SMBus transport for the same AD5592R core, translating the generic register/DAC/ADC/GPIO operations into SMBus word transactions and raw I2C reads.
- Key helpers are `ad5593r_read_word()`, `ad5593r_write_dac()`, `ad5593r_read_adc()`, `ad5593r_reg_read()`, and the `ad5593r_rw_ops` table used by the common probe/remove path.
- Integration depends on an I2C adapter with SMBus and raw I2C support plus the shared base module; visible risk is the functionality check only requires `I2C_FUNC_SMBUS_BYTE | I2C_FUNC_I2C` even though the implementation also uses `i2c_smbus_write_word_swapped()`.

## `sources/bpf-next/drivers/iio/dac/ad5624r.h`
- Small family header for AD5624R/AD5644R/AD5664R SPI DACs; it defines command/address constants, powerdown encodings, chip metadata, runtime state, and the supported device ID enum.
- Important symbols are the `AD5624R_CMD_*` and `AD5624R_LDAC_PWRDN_*` constants, `struct ad5624r_chip_info`, and `struct ad5624r_state`.
- Its integration role is purely declarative for `ad5624r_spi.c`; study note: the state keeps reference/powerdown policy but no transport buffer or lock, so transport code must serialize access if concurrency matters.

## `sources/bpf-next/drivers/iio/dac/ad5624r_spi.c`
- SPI IIO driver for the AD5624R/AD5644R/AD5664R family; it packs 24-bit command frames, exposes `raw` writes plus `scale`, and implements per-channel powerdown sysfs.
- Important pieces are `ad5624r_spi_write()`, `ad5624r_write_raw()`, `ad5624r_ext_info`, the channel macros with per-resolution `shift`, and `ad5624r_chip_info_tbl` mapping device IDs to channels and internal reference values.
- Dependencies are SPI, IIO, regulators `vref` or legacy `vcc`, and `ad5624r.h`; visible risk is a probe-order bug: `st->vref_mv` is computed from `st->chip_info->int_vref_mv` before `st->chip_info` is assigned.

## `sources/bpf-next/drivers/iio/dac/ad5686-spi.c`
- SPI bus front-end for the broad AD5686-family core; it chooses one of several frame formats depending on `regmap_type` and forwards generic probe work to `ad5686_probe()`.
- Key functions are `ad5686_spi_write()`, `ad5686_spi_read()`, and `ad5686_spi_probe()`; the write/read path switches among `AD5310_REGMAP`, `AD5683_REGMAP`, and `AD5686_REGMAP`.
- Integration depends on `ad5686.h`/`ad5686.c` plus SPI; study note: `AD5310_REGMAP` explicitly has no SPI readback support, so shared `read_raw()` can return `-ENOTSUPP` for those parts.

## `sources/bpf-next/drivers/iio/dac/ad5686.c`
- Common IIO core for many single-, dual-, quad-, octal-, and 16-channel DAC variants; it centralizes channel tables, scaling, raw read/write, per-channel powerdown state, and reference-selection setup.
- Important symbols are the many `DECLARE_*_CHANNELS` macros, `ad5686_chip_info_tbl`, `ad5686_read_raw()`/`ad5686_write_raw()`, `ad5686_write_dac_powerdown()`, and `ad5686_probe()` with `regmap_type`-specific reference control.
- It integrates with both SPI and I2C transports through `write`/`read` callbacks; visible risks are `write_raw()` allowing `val == 1 << realbits` because it uses `>` instead of `>=`, and probe collapsing `ref_bit_msk` into `!!val`, which looks wrong for control-register variants where the reference-enable bit is not bit 0.

## `sources/bpf-next/drivers/iio/dac/ad5686.h`
- Shared protocol/ABI header for the AD5686 family; it defines command packing macros, device and register-map enums, chip metadata, transport callback types, and runtime state layout.
- Important items are `AD5686_CMD()`, `AD5686_ADDR()`, `enum ad5686_supported_device_ids`, `enum ad5686_regmap_type`, `struct ad5686_chip_info`, and `struct ad5686_state`.
- Integration role is to keep the common core and SPI/I2C front-ends consistent; study note: the `data[3]` scratch buffer layout is part of the implicit bus-driver contract and is relied on by both transport implementations.

## `sources/bpf-next/drivers/iio/dac/ad5696-i2c.c`
- I2C front-end for the AD5686-family core, used for the AD5311R/AD5337R/AD5338R/AD5671R/AD5673R/AD5675R/AD5677R/AD569x subset.
- Key helpers are `ad5686_i2c_write()`, `ad5686_i2c_read()`, and `ad5686_i2c_probe()`; the bus format is 3-byte command writes and a 2-message readback after a NOOP/address stage.
- Integration depends on the shared core and `ad5686.h`; visible risk is that `ad5686_i2c_read()` only checks `i2c_transfer() < 0`, so short transfers are not treated as errors.

## `sources/bpf-next/drivers/iio/dac/ad5755.c`
- Feature-rich quad DAC driver covering AD5755/5757/5735/5737, with mode-dependent voltage/current channels, calibration registers, per-channel powerdown, slew control, and DC-DC converter configuration from firmware.
- Important symbols are the large register/bitfield set, `struct ad5755_platform_data`, `ad5755_parse_fw()`, `ad5755_setup_pdata()`, `ad5755_chan_reg_info()`, and the `ad5755_chip_info_tbl` that distinguishes 14-bit vs 16-bit and voltage-capable vs current-only parts.
- Dependencies are SPI, IIO, and device properties like `adi,mode`, `adi,dc-dc-freq-hz`, `adi,dc-dc-max-microvolt`, and `adi,slew`; visible risks are that `ad5755_set_channel_pwr_down()` ignores errors from internal control-register writes and that `ad5755_parse_fw()` can silently fall back to defaults after malformed firmware input.

## `sources/bpf-next/drivers/iio/dac/ad5758.c`
- Single-channel AD5758 driver with a fairly involved register model: reset/calibration-memory refresh, DC-DC mode/current limit, output range selection, optional slew-time synthesis, powerdown control, and debugfs register access.
- Important pieces are `ad5758_parse_dt()`, `ad5758_init()`, `ad5758_set_dc_dc_conv_mode()`, `ad5758_slew_rate_config()`, `ad5758_set_out_range()`, and the voltage/current range tables keyed by device-tree properties.
- Integration depends on SPI and mandatory firmware properties such as `adi,dc-dc-mode` and one of `adi,range-microvolt` / `adi,range-microamp`; study notes are that CRC is explicitly disabled because the driver does not support it, and the current-range enum/comment naming is internally inconsistent around the 4 mA range.

## `sources/bpf-next/drivers/iio/dac/ad5761.c`
- Single-channel SPI DAC driver for AD5721/AD5721R/AD5761/AD5761R, supporting raw writes plus computed scale/offset based on a selected output range and internal/external reference source.
- Important symbols are `ad5761_range_params[]`, `_ad5761_spi_write()`/`_ad5761_spi_read()`, `ad5761_spi_set_range()`, and the `ad5761_chip_infos[]` table that maps resolution and internal-reference availability.
- Dependencies are SPI, an optional `vref` regulator, and optional platform data `voltage_range`; visible risks are that `_ad5761_spi_read()` stores returned data even if the SPI transfer fails and there is no DT parsing for range selection in this file.

## `sources/bpf-next/drivers/iio/dac/ad5764.c`
- Quad-channel SPI DAC driver for AD5764/AD5764R/AD5744/AD5744R with raw output, calibration bias/scale read-write access, and computed scale/offset from either internal or per-pair external references.
- Important symbols are `AD5764_REG_*` register selectors, `ad5764_write()`/`ad5764_read()`, `ad5764_chan_info_to_reg()`, the channel macros for 14-bit vs 16-bit parts, and dual-supply handling via `vrefAB`/`vrefCD`.
- Integration depends on SPI, IIO, and external regulators for non-`R` parts; study note: the driver uses manual register/unregister and explicit regulator disable paths rather than full devm registration.

## `sources/bpf-next/drivers/iio/dac/ad5766.c`
- Large multi-channel DAC driver for AD5766/AD5767: sets an output span from firmware, exposes 16 per-channel outputs, has dither configuration sysfs, and supports triggered output buffering for batch updates.
- Important symbols are the command set (`AD5766_CMD_*`), dither bitfield helpers, `ad5766_default_setup()`, `ad5766_trigger_handler()`, and the channel/ext_info declarations for dither enable/invert/source/scale.
- Visible risks are significant: helper `ad5766_write()` always wraps writes as `AD5766_CMD_WR_DAC_REG(dac)`, but several sysfs paths pass full command opcodes into it, so dither/power config writes appear to be encoded incorrectly; also `for_each_set_bit(..., st->chip_info->num_channels - 1)` in the trigger path looks off by one and can skip the last channel.

## `sources/bpf-next/drivers/iio/dac/ad5770r.c`
- Regmap-based SPI driver for the 6-channel AD5770R current DAC, with per-channel output-range selection from child nodes, low-pass filter control, powerdown sysfs, and internal/external reference selection.
- Important symbols are `ad5770r_rng_tbl`, `ad5770r_set_output_mode()`, `ad5770r_channel_config()`, filter tables, `ad5770r_set_reference()`, and the `ad5770r_channels[]` IIO layout.
- Dependencies are SPI+regmap, optional reset GPIO, `vref` regulator, and exactly six firmware child nodes carrying `reg` and `adi,range-microamp`; visible risks are lack of raw-code range validation in `write_raw()` and `output_mode[].out_scale` never being populated before programming `AD5770R_OUTPUT_RANGE()`.

## `sources/bpf-next/drivers/iio/dac/ad5791.c`
- High-resolution single-channel DAC driver family (AD5760/5780/5781/5790/5791) with raw read/write, scale/offset, powerdown sysfs, and optional high-rate SPI offload streaming via DMAengine and SPI offload triggers.
- Important pieces are the 24-bit register protocol helpers, `AD5791_DEFINE_CHIP_INFO()` variants, `ad5791_set_sample_freq()`, `ad5791_offload_setup()`, and probe-time control-register composition using linearity compensation and optional `rbuf` gain mode.
- Dependencies span SPI, optional reset/clear/ldac GPIOs, positive/negative reference regulators or platform data, IIO DMAengine buffer support, and SPI offload support; visible risks are silent truncation of out-of-range raw writes (`mask` instead of reject) and degraded scaling/compensation if references are missing but the driver only warns.

## `sources/bpf-next/drivers/iio/dac/ad7293.c`
- Mixed-signal SPI driver for AD7293 exposing ADC voltages, current-sense, temperatures, and DAC outputs through a paged register protocol with on-demand conversion sequencing and per-channel offset/scale controls.
- Important symbols are the paged register macros (`AD7293_PAGE`, `AD7293_R1B`/`R2B`), page cache in `ad7293_page_select()`, conversion helpers `ad7293_ch_read_raw()`, scale/offset helpers for ADC/DAC/current paths, and the broad `ad7293_channels[]` table.
- Integration depends on SPI, optional reset GPIO, regulators `avdd`, `vdrive`, optional `vrefin`, and IIO debugfs access; study notes are that locking is essential because page selection is global state, and the exported scale/offset values are raw device enums/register fields rather than immediately converted engineering units.

## `sources/bpf-next/drivers/iio/dac/ad7303.c`
- Simple dual 8-bit SPI DAC driver with cached output codes, optional external reference selection, `scale` derived from regulators, and per-channel powerdown exposed via ext_info.
- Important pieces are `struct ad7303_state`, `ad7303_write()`, `ad7303_get_vref()`, powerdown sysfs handlers, and the small two-channel `ad7303_channels[]` definition.
- Dependencies are SPI, mandatory `Vdd`, optional `REF`, and IIO direct mode; visible risk is that `ad7303_write_dac_powerdown()` ignores the result of the actual SPI write and always returns success length after updating the cached config.

## `sources/bpf-next/drivers/iio/dac/ad8460.c`
- Newer waveform-generator/high-voltage DAC driver with regmap control plane, DMAengine output buffer support, APG/toggle mode, 16 programmable waveform words, optional temperature feedback via an IIO consumer, and configurable fault thresholds/events.
- Important symbols are the control-register bitfields, `ad8460_enable_apg_mode()`, `ad8460_set_hvdac_word()`, raw sysfs ext attributes `raw0..raw15`, `toggle_en`, `symbol`, `powerdown`, the fault-threshold helpers, and DMA buffer pre/post-enable hooks.
- Dependencies include SPI+regmap, many regulators, optional reset GPIO, a sync clock, optional `"ad8460-tmp"` IIO consumer channel, and DMA buffer infrastructure; visible risks are sysfs write handlers like `ad8460_dac_input_write()`/`ad8460_write_symbol()` returning `0` on success instead of `len`, which violates normal sysfs write semantics.

## `sources/bpf-next/drivers/iio/dac/ad8801.c`
- Minimal 8-channel SPI DAC driver for AD8801/AD8803 that only caches written raw codes and reports scale/offset from one or two reference regulators.
- Important symbols are `struct ad8801_state`, `ad8801_spi_write()`, `ad8801_read_raw()`/`ad8801_write_raw()`, and the shared `ad8801_channels[]` layout.
- Integration depends on SPI and regulators `vrefh` plus optional `vrefl` for AD8803; study risk is the absence of locking around the SPI write path and software cache.

## `sources/bpf-next/drivers/iio/dac/ad9739a.c`
- Control-plane driver for the high-speed AD9739A DAC; it validates the DAC clock, performs reset and LVDS/Mu locking sequences, optionally programs full-scale current, and integrates with an IIO backend that supplies waveform data.
- Important pieces are the regmap register model, `ad9739a_init()` lock-acquisition loops, the `operating_mode` IIO enum, `ad9739a_buffer_preenable()`/`postdisable()` switching backend data sources, and backend setup in probe.
- Dependencies are SPI+regmap, a very fast input clock, optional reset GPIO, and the IIO backend framework; study notes are that this driver does not expose per-sample writes itself because actual data movement is delegated to the backend buffer path, and initialization is sensitive to repeated lock attempts as recommended by the datasheet.
