## `sources/bpf-next/drivers/iio/dac/adi-axi-dac.c`
- Purpose: IIO backend driver for Analog Devices AXI DAC FPGA IP, with a generic mode and an `axi-ad3552r` mode that also acts as a transport/control shim for an attached AD3552R high-speed DAC child device.
- Important symbols/config: large AXI register map (`AXI_DAC_*`), `struct axi_dac_state`, DDS tone sysfs extensions (`frequency{0,1}`, `scale{0,1}`, `phase{0,1}`), backend ops tables `axi_dac_generic_ops` and `axi_ad3552r_ops`, DT matches `adi,axi-dac-9.1.b` and `adi,axi-ad3552r`.
- Dependencies/integration/risk: depends on `regmap`, `iio_backend`, DMA-engine IIO buffers, clocks, firmware child nodes, and `ad3552r-hs` platform data hooks; probe enforces major-version compatibility and forces `R1_MODE` for per-channel DMA behavior. Watch the sample-rate retune loop in `axi_dac_set_sample_rate()`: it passes `tone` as `freq` and `freq` as `tone_2` to `__axi_dac_frequency_set()`, which looks like an argument-order bug and could corrupt DDS retuning.

## `sources/bpf-next/drivers/iio/dac/cio-dac.c`
- Purpose: ISA IIO driver for Measurement Computing CIO-DAC boards, exposing up to 16 output voltage channels with raw read/write only.
- Important symbols/config: module parameter `base[]`, fixed `CIO_DAC_NUM_CHAN=16`, port-space regmap with `precious_reg` for every register because reads may trigger hardware transfer when the XFER jumper is fitted.
- Dependencies/integration/risk: uses ISA core, I/O port regmap, and static channel table; write path hard-limits values to 12-bit (`<=4095`) even though channel descriptors do not advertise scale/bit width. Study point: all variants are treated as 16 channels and no per-board feature differentiation is visible here.

## `sources/bpf-next/drivers/iio/dac/dpot-dac.c`
- Purpose: emulates a DAC by driving a digital potentiometer used as a divider on a `vref` regulator.
- Important symbols/config: `struct dpot_dac`, single output channel with RAW and SCALE, `dpot_dac_channel_max_ohms()` derives full resistance from the consumer IIO channel’s max raw plus scale format.
- Dependencies/integration/risk: depends on IIO consumer APIs and regulator APIs; requires the consumed channel to be `IIO_RESISTANCE`. Scale computation branches on `IIO_VAL_INT`, `IIO_VAL_FRACTIONAL`, and `IIO_VAL_FRACTIONAL_LOG2`, so odd dpot providers with other scale encodings are rejected.

## `sources/bpf-next/drivers/iio/dac/ds4424.c`
- Purpose: I2C IIO driver for Maxim DS4402/4404/4422/4424 current DACs, exposing signed source/sink current steps and optional per-channel scale when `maxim,rfs-ohms` is supplied.
- Important symbols/config: per-chip `ds4424_chip_info`, signed raw handling via `DS4424_DAC_SOURCE`, regmap access tables for 2-channel vs 4-channel parts, suspend/resume that zeros outputs with cache bypass and then restores cached values.
- Dependencies/integration/risk: uses regulator power-on, regmap cache priming from bootloader-programmed values, DT/firmware property `maxim,rfs-ohms`; scale is reported as mA/step from `vref_mV / (rfs * denom)`. Risk: runtime state assumes regulator enable/disable around probe/remove only; no devm action is used for emergency rollback beyond explicit `fail:` path.

## `sources/bpf-next/drivers/iio/dac/lpc18xx_dac.c`
- Purpose: simple MMIO IIO DAC driver for the NXP LPC18xx on-chip DAC, with direct raw writes and scale from `vref`.
- Important symbols/config: `LPC18XX_DAC_CR` value field is 10-bit shifted by 6; write path always sets `LPC18XX_DAC_CR_BIAS` and enables `LPC18XX_DAC_CTRL_DMA_ENA` after each raw write.
- Dependencies/integration/risk: depends on platform MMIO, clock, regulator, mutex; unsupported features are explicitly documented as interrupts and DMA despite `DMA_ENA` being written in control register. Study note: channel ABI is minimal and there is no powerdown or buffered mode exposure.

## `sources/bpf-next/drivers/iio/dac/ltc1660.c`
- Purpose: SPI IIO driver for Linear LTC1660/LTC1665 octal DACs, differing mainly by per-channel resolution (10-bit vs 8-bit).
- Important symbols/config: 4-bit reg / 12-bit val regmap, software shadow `value[]` for RAW reads, `ltc1660_channels` indexed by device ID, PM hooks that send wake/sleep register writes.
- Dependencies/integration/risk: depends on SPI regmap and `vref` regulator; scale uses live regulator voltage and `scan_type.realbits`. RAW reads are shadow-only, so they reflect writes made through this driver rather than hardware state readback.

## `sources/bpf-next/drivers/iio/dac/ltc2632.c`
- Purpose: SPI IIO driver for the LTC2632/2634/2636 and LTC2654 family, spanning 2/4/8 channels and 8/10/12/16-bit variants with selectable internal or external reference.
- Important symbols/config: 24-bit command packing in `ltc2632_spi_write()`, huge `ltc2632_chip_info` table, per-channel `powerdown` sysfs ext attribute backed only by `powerdown_cache_mask`, and reference setup via `LTC2632_CMD_INTERNAL_REFER`/`_EXTERNAL_REFER`.
- Dependencies/integration/risk: uses SPI, optional `vref` regulator via `devm_regulator_get_enable_read_voltage()`, and IIO ext-info. Risk: `powerdown` sysfs cache does not distinguish enable from disable on the wire because both cases send `LTC2632_CMD_POWERDOWN_DAC_N`; the shadow state can diverge from actual chip behavior.

## `sources/bpf-next/drivers/iio/dac/ltc2664.c`
- Purpose: SPI IIO driver for LTC2664 voltage-output DACs and LTC2672 current-output DACs, including per-channel span selection, powerdown, and toggle-mode dual input registers.
- Important symbols/config: chip abstraction in `ltc2664_chip_info`, channel runtime state `struct ltc2664_chan`, span lookup helpers, extra sysfs for `raw0/raw1`, `toggle_en`, `symbol`, `powerdown`, and current-mode `rfsadj` support.
- Dependencies/integration/risk: depends on SPI regmap, multiple regulators, optional reset GPIO, per-child firmware nodes describing `reg`, `adi,toggle-mode`, `output-range-microvolt`, `output-range-microamp`, and chip-global properties like `adi,manual-span-operation-config` and `adi,rfsadj-ohms`. Risk areas are dense stateful ABI paths: raw register cache is software-only, toggle mode mutates channel metadata at probe, and scale/offset correctness depends on span setup having succeeded.

## `sources/bpf-next/drivers/iio/dac/ltc2688.c`
- Purpose: SPI IIO driver for the 16-channel LTC2688 SoftSpan DAC, with optional per-channel toggle or dither modes, programmable span/offset/gain calibration, and external trigger clock inputs.
- Important symbols/config: custom `regmap_bus` for split read transaction, `struct ltc2688_chan` holding dither frequency table and mode flags, rich ext-info sets for toggle and dither ABI, channel settings bits (`SPAN`, `OVERRANGE`, `TD_SEL`, `DIT_PER`, `DIT_PH`, `MODE`).
- Dependencies/integration/risk: depends on SPI, regulators, optional `clr` GPIO, optional child clocks via `devm_get_clk_from_child()`, and child-node properties such as `adi,output-range-microvolt`, `adi,toggle-mode`, `adi,toggle-dither-input`, `adi,overrange`. Study note: available dither frequencies are runtime-derived from the trigger clock, and input-B semantics change between toggle and dither, so ABI interpretation is mode-sensitive.

## `sources/bpf-next/drivers/iio/dac/m62332.c`
- Purpose: I2C IIO driver for the Mitsubishi M62332 dual 8-bit DAC, with regulator-assisted output enable/disable behavior.
- Important symbols/config: software shadows `raw[]` and suspend/resume `save[]`, `m62332_set_value()` enabling `vcc` before nonzero writes and disabling it when a channel is set to zero.
- Dependencies/integration/risk: depends on I2C, regulator, mutex, and PM. Risk: regulator control is channel-local but shared, so setting one channel to zero can disable `vcc` even if the other channel still has a nonzero cached output.

## `sources/bpf-next/drivers/iio/dac/max22007.c`
- Purpose: SPI IIO driver for the 4-channel MAX22007 mixed voltage/current output DAC with per-channel mode selection from firmware.
- Important symbols/config: CRC-protected custom regmap bus, child-node parsing of `adi,ch-func` to choose `IIO_VOLTAGE` vs `IIO_CURRENT`, channel power state in `MAX22007_CHANNEL_MODE_REG`, and transparent DAC latch configuration.
- Dependencies/integration/risk: depends on SPI, three regulators, optional reset GPIO, and ADI dt-binding constants from `adi,ad74413r.h`. Risk: `max22007_spi_read()` always folds two returned bytes into the CRC even when `val_size` may differ, and the regmap config uses `reg_shift = -1`, which is unusual and worth verifying against the device framing rules.

## `sources/bpf-next/drivers/iio/dac/max517.c`
- Purpose: compact I2C IIO driver for MAX517/518/519/520/521 8-bit DAC families with 1/2/4/8 channels.
- Important symbols/config: command byte doubles as channel selector, per-channel `vref_mv[]` taken from platform data except MAX518/default 5V case, suspend/resume emits single-byte powerdown/powerup commands.
- Dependencies/integration/risk: pure I2C plus legacy platform-data configuration from `linux/iio/dac/max517.h`; no regulator or DT parsing is present. Study note: only scale is readable, raw reads are not implemented because the device lacks readback handling here.

## `sources/bpf-next/drivers/iio/dac/max5522.c`
- Purpose: SPI IIO driver for the dual 10-bit MAX5522 voltage DAC.
- Important symbols/config: 4-bit register / 12-bit value regmap, `dac_cache[]` shadow for RAW reads, scale from `vrefin`, and channel-to-register mapping via `MAX5522_REG_DATA()`.
- Dependencies/integration/risk: depends on SPI regmap and a required `vrefin` regulator. Study note: the code defines a chip-info table but probe hardwires `max5522_channels` and the single known part, so the abstraction is forward-looking rather than actively used.

## `sources/bpf-next/drivers/iio/dac/max5821.c`
- Purpose: I2C IIO driver for the dual 10-bit MAX5821 DAC with readable outputs and programmable per-channel powerdown mode.
- Important symbols/config: command encoding arrays for read/write, ext-info for `powerdown` and enum `powerdown_mode`, runtime arrays `powerdown[]` and `powerdown_mode[]`, regulator-backed `vref_mv`.
- Dependencies/integration/risk: depends on I2C, regulator, mutex, PM, and OF match `maxim,max5821`. Risk: `max5821_write_dac_powerdown()` updates shadow state before I2C sync; failed transactions can leave software and hardware mode out of sync.

## `sources/bpf-next/drivers/iio/dac/mcp4725.c`
- Purpose: I2C IIO driver for Microchip MCP4725/MCP4726 single-channel 12-bit DACs, including EEPROM store and powerdown/reference mode control.
- Important symbols/config: chip-specific `mcp4725_chip_info`, `store_eeprom` sysfs attribute, reference mode selection among VDD / external unbuffered / external buffered, and distinct powerdown mode enums for MCP4725 vs MCP4726.
- Dependencies/integration/risk: depends on I2C, regulators `vdd` and optional `vref`, DT/platform data properties (`vref-supply`, `microchip,vref-buffered`). Risk: `mcp4725_write_raw()` updates `data->dac_value` even if `mcp4725_set_value()` fails, so RAW shadow can drift from hardware.

## `sources/bpf-next/drivers/iio/dac/mcp4728.c`
- Purpose: I2C IIO driver for the quad-channel MCP4728, with per-channel raw value, selectable scale via VDD/internal reference gain combinations, powerdown, and EEPROM commit.
- Important symbols/config: per-channel state `mcp4728_channel_data`, `store_eeprom`, scale availability table `scales_avail[]`, multiwrite config path `mcp4728_program_channel_cfg()`, and init readback from the device’s EEPROM-backed startup state.
- Dependencies/integration/risk: depends on I2C, `vdd` regulator, PM, and IIO ext-info/enums. Study note: channel state is faithfully mirrored from hardware at probe, unlike several other simple DAC drivers in this set.

## `sources/bpf-next/drivers/iio/dac/mcp47feb02.c`
- Purpose: feature-rich I2C regmap driver for a large MCP47FEBxx/MCP47FVBxx family with 1/2/4/8 channels, 8/10/12-bit resolution variants, optional EEPROM, multiple reference sources, gain, labels, and per-channel powerdown.
- Important symbols/config: exhaustive `mcp47feb02_features` tables, volatile and nonvolatile register maps, firmware-driven channel enumeration via child nodes and labels, scale tables per reference domain (`scale`/`scale_1`), and `store_eeprom` that copies current volatile settings into NV registers after EEWA polling.
- Dependencies/integration/risk: depends on I2C regmap, regulators `vdd`, optional `vref`, optional `vref1`, child-node `reg` and `label`, plus `microchip,vref-buffered` / `microchip,vref1-buffered`. Risk: there are duplicated volatile regmap ranges, several typo-prone register/address macros, and resume writes `pd_mode` bits into `MCP47FEB02_VREF_REG_ADDR`, which looks suspicious because powerdown state should not target the VREF register.

## `sources/bpf-next/drivers/iio/dac/mcp4821.c`
- Purpose: SPI IIO driver for MCP4801/4802/4811/4812/4821/4822 parts, covering single/dual channel and 8/10/12-bit variants.
- Important symbols/config: `mcp4821_chip_info_table`, fixed internal reference assumption `MCP4821_2X_GAIN_VREF_MV = 4096`, and command packing with `MCP4821_ACTIVE_MODE` plus optional `MCP4802_SECOND_CHAN`.
- Dependencies/integration/risk: pure SPI with no regulator handling despite TODO comments; RAW reads are shadow-only from `dac_value[]`. Study note: gain is fixed at the driver’s assumed 2x mode and not exposed to userspace.

## `sources/bpf-next/drivers/iio/dac/mcp4922.c`
- Purpose: SPI IIO driver for MCP4902/MCP4912/MCP4921/MCP4922 DACs, reusing a common write format with per-device resolution/channel count.
- Important symbols/config: `mcp4922_spi_write()` builds the command nibble, `mcp4922_channels` is indexed by device ID, scale is derived from live `vref` voltage and channel realbits.
- Dependencies/integration/risk: depends on SPI and a `vref` regulator. Risk: after a successful write, `state->value[chan->channel]` stores the shifted transfer word rather than the unshifted raw code, so RAW readback for 8/10-bit variants appears inconsistent with userspace input.

## `sources/bpf-next/drivers/iio/dac/rohm-bd79703.c`
- Purpose: SPI regmap driver for ROHM BD79700/701/702/703 multi-channel DAC variants with differing channel counts and supply/reference wiring.
- Important symbols/config: address-as-mode trick described in comments, per-variant channel tables including non-linear addressing for BD79702, scale-only read support and direct raw write support.
- Dependencies/integration/risk: depends on SPI regmap and regulators (`vcc`, plus `vfs` on parts that have it). Study note: the driver initializes all outputs to zero using `BD79703_REG_OUT_ALL`, but has no raw readback shadow, so only scale is readable.

## `sources/bpf-next/drivers/iio/dac/stm32-dac-core.c`
- Purpose: shared STM32 DAC core driver that owns the common MMIO block, clocks, reference regulator, optional reset, runtime PM, and child-device population.
- Important symbols/config: `struct stm32_dac_priv`, `stm32_dac_core_hw_start()/hw_stop()`, optional H7 `HFSEL` handling via `stm32_dac_cfg`, and `of_platform_populate()` for per-channel child devices.
- Dependencies/integration/risk: depends on `stm32-dac-core.h`, MMIO regmap clock helper, reset control, regulators, runtime PM, and DT compatibles `st,stm32f4-dac-core` / `st,stm32h7-dac-core`. Study note: this file does not expose channels directly; it provides the shared power/regmap context consumed by `stm32-dac.c`.

## `sources/bpf-next/drivers/iio/dac/stm32-dac-core.h`
- Purpose: common register definitions and shared-state struct for STM32 DAC core/child drivers.
- Important symbols/config: register offsets (`STM32_DAC_CR`, `DHR12R1`, `DHR12R2`, `DOR1`, `DOR2`), enable bits `EN1/EN2`, H7 high-frequency bit `HFSEL`, and `struct stm32_dac_common`.
- Dependencies/integration/risk: header-level coupling between the core platform driver and the per-channel IIO driver; no logic here, but ABI assumptions such as register layout and 12-bit holding/output registers are centralized.

## `sources/bpf-next/drivers/iio/dac/stm32-dac.c`
- Purpose: per-channel STM32 DAC IIO driver instantiated as DT child devices under the core driver, exposing a single DAC output per IIO device.
- Important symbols/config: runtime enable/disable via `stm32_dac_set_enable_state()`, RAW and SCALE handling against shared `regmap`, ext-info `powerdown`/`powerdown_mode`, and `stm32_dac_chan_of_init()` mapping child-node `reg` to channel 1 or 2.
- Dependencies/integration/risk: depends on `stm32-dac-core.h`, runtime PM from the core device, and child DT nodes compatible with `st,stm32-dac`. Risk: `stm32_dac_suspend()` returns `-EBUSY` if the channel is still enabled, so userspace must power down outputs before system suspend.
