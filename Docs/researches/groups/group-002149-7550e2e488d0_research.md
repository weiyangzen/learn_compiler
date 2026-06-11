## `sources/bpf-next/drivers/media/i2c/rj54n1cb0c.c`
- Purpose: V4L2 I2C subdevice driver for the Sharp `RJ54N1CB0C` CMOS sensor, handling power, register init, format negotiation, crop/scale, and a small control set.
- Important symbols/config:
  - Large banked register map (`RJ54N1_*`), banked through register `0xff`; `reg_read()`/`reg_write()` cache `rj54n1->bank`.
  - Static init tables `bank_4`, `bank_5`, `bank_7`, `bank_8`, `bank_10` encode vendor setup sequences.
  - `struct rj54n1` stores V4L2 subdev/control state, active format, crop rectangle, resize ratio, GPIOs, and derived `tgclk_mhz`.
  - `rj54n1_sensor_scale()` is the core geometry path: programs output size, resize factor, skip mask, WB window, antiflicker tuning, and resize trigger.
- Dependencies/integration:
  - Linux I2C SMBus byte ops, clocks, GPIO descriptors, V4L2 subdev/pad/control APIs.
  - Uses platform data (`struct rj54n1_pdata` from `media/i2c/rj54n1cb0c.h`) rather than DT/ACPI.
  - Registers as a single async V4L2 subdevice.
- Risks:
  - Heavy reliance on undocumented magic register tables and fixed sleeps (`230ms`, `700ms`).
  - Power/init is partly lazy in `set_fmt()` by probing `RJ54N1_RESET_STANDBY`, not via modern runtime PM.
  - Crop location is not programmable; comments note auto-centering only.
  - Old-style resource lifetime (`clk_get`, manual `gpiod_put`) is more error-prone than devm-managed patterns.
- Study notes:
  - Read `rj54n1_reg_init()` then `rj54n1_set_fmt()`/`rj54n1_sensor_scale()` together; that is the operational path.
  - The resize math and skip-mask programming are the most hardware-specific parts.

## `sources/bpf-next/drivers/media/i2c/s5c73m3/Makefile`
- Purpose: Build glue for the Samsung `S5C73M3` driver.
- Important symbols/config:
  - Composite module object: `s5c73m3-objs := s5c73m3-core.o s5c73m3-spi.o s5c73m3-ctrls.o`.
  - Enabled by `CONFIG_VIDEO_S5C73M3`.
- Dependencies/integration:
  - Splits transport/boot logic (`core` + `spi`) from V4L2 control handling (`ctrls`).
- Risks:
  - None in logic; main significance is that the driver is intentionally multi-translation-unit.
- Study notes:
  - Use this as the map: start with `s5c73m3.h`, then `core.c`, then `ctrls.c`, then `spi.c`.

## `sources/bpf-next/drivers/media/i2c/s5c73m3/s5c73m3-core.c`
- Purpose: Main Samsung `S5C73M3` camera/ISP driver. Handles I2C command transport, boot/firmware loading, power sequencing, media topology, streaming, format/frame-interval negotiation, and DT parsing.
- Important symbols/config:
  - Module params: `s5c73m3_dbg`, `boot_from_rom`, `update_fw`.
  - Resolution tables `s5c73m3_isp_resolutions[]` and `s5c73m3_jpeg_resolutions[]`; frame interval table `s5c73m3_intervals[]`.
  - Low-level command path: `s5c73m3_write()`, `s5c73m3_read()`, `s5c73m3_isp_command()`, `s5c73m3_check_status()`.
  - Boot paths: `s5c73m3_rom_boot()` vs `s5c73m3_spi_boot()`, with optional firmware download/update.
  - Two-subdev model:
    - `sensor_sd`: ISP/JPEG source pads from the sensor block.
    - `oif_sd`: output-interface subdev with sink pads plus a multiplexed source pad.
- Dependencies/integration:
  - Depends on `s5c73m3.h` register/command definitions.
  - Uses I2C for control, SPI for firmware transfer, regulators/GPIOs/clock for power, DT graph for CSI-2 endpoint parsing.
  - Registers `oif_sd` asynchronously, then internally registers `sensor_sd` and links pads.
- Risks:
  - Complex boot protocol with magic addresses and status polling; fragile to timing or undocumented silicon revisions.
  - `s5c73m3_read_fw_version()` passes `data` where a `u16 *` is expected and later dereferences `*data`; it works by using the first element only, but the call shape is easy to misread and audit poorly.
  - `s5c73m3_set_fmt()`/`s5c73m3_oif_set_fmt()` can set `ret = -EBUSY` for invalid pads instead of `-EINVAL`.
  - Power accounting in `s5c73m3_oif_set_power()` is refcount-like and mixed with boot/init side effects; this is subtle code to modify safely.
- Study notes:
  - Best reading order: probe/power (`s5c73m3_probe`, `__s5c73m3_power_on/off`), boot (`s5c73m3_isp_init`, ROM/SPI boot), then streaming/format paths.
  - The media graph split is central: many V4L2 ops target `oif_sd`, not `sensor_sd`.

## `sources/bpf-next/drivers/media/i2c/s5c73m3/s5c73m3-ctrls.c`
- Purpose: V4L2 control implementation for `S5C73M3`, translating standard controls into ISP commands.
- Important symbols/config:
  - AF status polling via `s5c73m3_get_af_status()` and volatile control hook `s5c73m3_g_volatile_ctrl()`.
  - Command translators for white balance, exposure/metering, AF, contrast/saturation/sharpness, ISO, stabilization, JPEG quality, scene mode, flicker mode, and 3A lock.
  - `s5c73m3_init_controls()` builds a large clustered control set and assigns it to `state->sensor_sd.ctrl_handler`.
- Dependencies/integration:
  - Calls back into `s5c73m3_read()` and `s5c73m3_isp_command()` from `core.c`.
  - Uses constants from `s5c73m3.h` for all firmware commands.
- Risks:
  - Control side effects depend on `state->power`; writes are deferred silently while unpowered.
  - `s5c73m3_set_auto_focus()` has nontrivial logic around `is_new` flags and clustered controls; regressions here will be hard to diagnose.
  - Several mappings assume V4L2 menu ordering matches the lookup tables exactly.
- Study notes:
  - The file is mostly policy/mapping, not transport.
  - Compare each control handler with its corresponding `COMM_*` register definitions in `s5c73m3.h`.

## `sources/bpf-next/drivers/media/i2c/s5c73m3/s5c73m3-spi.c`
- Purpose: SPI transport companion for `S5C73M3`, mainly for firmware download/readback support.
- Important symbols/config:
  - `spi_xmit()` wraps synchronous SPI transfers.
  - `s5c73m3_spi_write()` chunks firmware writes and appends a 32-byte zero padding transfer.
  - `s5c73m3_spi_read()` mirrors the chunking for reads.
  - Registers a per-driver SPI driver through `state->spidrv`.
- Dependencies/integration:
  - Tied to the `struct s5c73m3` instance from `s5c73m3.h`; `core.c` registers/unregisters this SPI driver.
  - OF match uses the same compatible string as the I2C side.
- Risks:
  - `s5c73m3_spi_probe()` recovers state via `container_of(spi->dev.driver, struct s5c73m3, spidrv.driver)`, which is unusual and tightly couples driver object lifetime/layout to state.
  - Pointer arithmetic on `void *` in `spi_write/read` depends on GNU C semantics.
- Study notes:
  - This file is small but important because firmware loading in `core.c` assumes SPI is already bound and working.

## `sources/bpf-next/drivers/media/i2c/s5c73m3/s5c73m3.h`
- Purpose: Shared ABI/header for the `S5C73M3` driver family.
- Important symbols/config:
  - Driver name, media bus formats, pad enums, firmware string lengths.
  - Extensive register and `COMM_*` command definitions for the ISP protocol.
  - Core state containers: `struct s5c73m3`, `struct s5c73m3_ctrls`, `struct s5c73m3_frame_size`, `struct s5c73m3_interval`.
  - Inline helpers `ctrl_to_sensor_sd()`, `sensor_sd_to_s5c73m3()`, `oif_sd_to_s5c73m3()`.
- Dependencies/integration:
  - Consumed by all three `s5c73m3-*` source files.
  - Encodes the implicit contract between core/controls/SPI pieces.
- Risks:
  - Dense register namespace makes accidental misuse easy; many names are command/result protocol fields rather than raw sensor registers.
  - `char fw_file_version[2]` intentionally lacks room for a terminator, so it must never be treated as a C string.
- Study notes:
  - Keep this open while reading the `.c` files; most logic is table-driven by these definitions.

## `sources/bpf-next/drivers/media/i2c/s5k3m5.c`
- Purpose: Modern V4L2 CCI/regmap-based driver for Samsung `S5K3M5`, with runtime PM, mode tables, standard controls, and stream enable/disable hooks.
- Important symbols/config:
  - Fixed topology: 4 CSI-2 lanes, 24 MHz MCLK, one link frequency (`602.5 MHz`).
  - Massive static register sequences: `burst_array_setting`, `init_array_setting`, and two mode tables.
  - `struct s5k3m5_mode` stores geometry/timing/default exposure plus a `cci_reg_sequence` list.
  - Control path updates gain/exposure/vblank/test pattern immediately when powered; flip controls are latched into stream start.
- Dependencies/integration:
  - Uses `devm_cci_regmap_init_i2c`, `cci_write`, `cci_multi_reg_write`, V4L2 subdev state helpers, fwnode parsing, runtime PM.
  - Registers as a sensor subdevice via `v4l2_async_register_subdev_sensor()`.
- Risks:
  - `s5k3m5_get_selection()` sets `sel->r.height = s5k3m5->mode->width`; this looks like a visible width/height typo.
  - Stream start writes chip/version/bootstrap registers manually before mode tables; failures here may look like mode issues but are really init-sequence issues.
  - The huge opaque register arrays are hard to audit and likely vendor-derived.
- Study notes:
  - This is a good example of newer sensor-driver structure versus older banked/command-style drivers.
  - Focus on `probe`, `init_controls`, `set_pad_format`, and `enable_streams` first.

## `sources/bpf-next/drivers/media/i2c/s5k5baf.c`
- Purpose: Driver for Samsung `S5K5BAF` sensor with embedded ISP, exposing both CIS and ISP-facing subdevices, firmware-backed tuning, crop/compose handling, and legacy command-buffer I2C access.
- Important symbols/config:
  - Two-page register interface (`PAGE_IF_HW`, `PAGE_IF_SW`) and indirect command buffer access (`REG_CMDWR_*`, `REG_CMDRD_*`, `REG_CMD_BUF`).
  - Firmware/setfile parser: `s5k5baf_fw_parse()` loads sequence bundles from `s5k5baf-cfg.bin` and identifies IDs for patch/CCM/CIS.
  - State tracks three rectangles: `crop_sink`, `compose`, `crop_source`, plus frame interval and cached auto-algorithm bits.
  - Hardware programming helpers split by domain: clocks, CCM, CIS tuning, cropping, exposure/WB/anti-flicker, test patterns.
- Dependencies/integration:
  - Uses DT graph parsing, regulators, GPIOs, legacy sensor clock helper, V4L2 subdev/media-entity APIs.
  - Registers ISP subdev asynchronously, then internally registers a CIS subdev and immutable pad link.
- Risks:
  - `s5k5baf_hw_set_mirror()` derives `flip` only from `vflip`; `hflip` control is clustered and handled, but the hardware value ignores it.
  - `s5k5baf_enum_frame_size()` on the ISP pad appears to swap min/max height assignments (`max_height` gets min constant, `min_height` gets CIS height).
  - Heavy dependence on opaque external firmware/setfile; behavior without it is deliberately degraded.
  - Error handling is stateful via `state->error`, which simplifies call sites but makes sequencing bugs harder to localize.
- Study notes:
  - Read the firmware/setfile format comments carefully; they explain how much of the real sensor programming is externalized.
  - Crop/compose logic is one of the more involved geometry implementations in this subset.

## `sources/bpf-next/drivers/media/i2c/s5k6a3.c`
- Purpose: Minimal V4L2 subdevice driver for Samsung `S5K6A3`, mainly format negotiation and explicit power sequencing.
- Important symbols/config:
  - Single raw Bayer format (`MEDIA_BUS_FMT_SGRBG10_1X10`).
  - Fixed sensor bounds and default frame size.
  - `__s5k6a3_power_on/off()` implement regulator/clock/reset sequencing, with runtime PM bookkeeping.
- Dependencies/integration:
  - Uses legacy sensor clock helper, regulator bulk APIs, GPIO reset, async V4L2 subdev registration.
  - No stream control or register programming is visible here; this file is mostly topology/power.
- Risks:
  - No chip-ID probe or register-level validation; successful binding depends on platform matching and power path only.
  - Runtime PM is used only as a generic dependency (`pm_runtime_get/put`) with `pm_runtime_no_callbacks()`, so actual suspend/resume behavior is thin.
- Study notes:
  - This is the simplest driver in the set and a good baseline for comparing newer/older V4L2 sensor skeletons.

## `sources/bpf-next/drivers/media/i2c/s5kjn1.c`
- Purpose: Modern CCI/regmap-based Samsung `S5KJN1` driver with runtime PM, static mode tables, standard controls, and streaming hooks.
- Important symbols/config:
  - Fixed hardware assumptions: 4 CSI-2 lanes, 24 MHz MCLK, one link frequency (`700 MHz`).
  - Two supported modes with different timing/exposure margins.
  - Register programming split between a common `init_array_setting` and per-mode `cci_reg_sequence` tables.
  - Unlike `s5k3m5`, orientation is written immediately through `S5KJN1_REG_ORIENTATION`, not bundled into stream-on.
- Dependencies/integration:
  - Same modern sensor stack as `s5k3m5`: CCI regmap, V4L2 subdev state, fwnode hardware config checks, runtime PM, async sensor registration.
  - Optional regulators are individually acquired and conditionally enabled/disabled.
- Risks:
  - `s5kjn1_get_selection()` has the same apparent typo as `s5k3m5`: `height` is filled from `mode->width`.
  - Optional-supply power sequencing is asymmetric and timing-sensitive; edits here need care because delays are part of the contract.
  - Large opaque init/mode tables dominate actual sensor behavior.
- Study notes:
  - Structurally very similar to `s5k3m5`; compare them to see what is standardized versus sensor-specific.
  - The exposure-margin-per-mode pattern is a useful detail when studying VBLANK/exposure coupling.
