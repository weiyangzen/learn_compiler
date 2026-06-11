## `sources/bpf-next/drivers/media/i2c/alvium-csi2.c`
- Purpose: V4L2 subdevice driver for Allied Vision Alvium CSI-2 cameras over I2C/CCI; it discovers BCRM/GenCP capabilities, configures CSI-2 transport, exposes controls, and starts/stops streaming with runtime PM.
- Important symbols: `alvium_csi2_fmts` maps media-bus formats to Alvium MIPI/Bayer register encodings; `alvium_read`/`alvium_write` remap `REG_BCRM_V4L2` pseudo-addresses through `bcrm_addr`; `alvium_write_hshake` wraps BCRM writes with handshake polling; `alvium_get_hw_info` and `alvium_hw_init` are the main probe/runtime bring-up steps.
- Dependencies/integration: tightly coupled to V4L2 subdev, control, fwnode, runtime PM, regulator, and `v4l2-cci`/`regmap` helpers; DT endpoint data (`num_data_lanes`, `link_frequencies`) drives lane/clock programming; probe registers async subdev and media entity.
- Risks/study notes: visible logic issues include `alvium_set_ctrl_auto_exposure()` writing `REG_BCRM_WHITE_BALANCE_AUTO_RW` instead of `REG_BCRM_EXPOSURE_AUTO_RW`, `alvium_get_sharpness_params()` reading `REG_BCRM_BLACK_LEVEL_MAX_R` instead of sharpness max, `alvium_get_host_supp_csi_lanes()` reading the current-lane register instead of the supported-lanes inquiry register, `alvium_set_fmt()` overwriting sanitized `fmt->code` with the caller’s raw format, and `alvium_get_dt_data()` not releasing the endpoint handle on success; frame-rate units also look ambiguous (`set frame rate: ... us` while programming frame-rate registers).

## `sources/bpf-next/drivers/media/i2c/alvium-csi2.h`
- Purpose: shared register/ABI definition header for the Alvium CSI-2 driver, covering BCRM/GenCP offsets, format enums, capability bitfields, control state, and `struct alvium_dev`.
- Important symbols: `REG_BCRM_V4L2_*` macros encode “BCRM-relative” register addresses; `enum alvium_mipi_fmt`, `enum alvium_av_mipi_bit`, and `enum alvium_av_bayer_bit` underpin format filtering; `struct alvium_avail_feat`, `struct alvium_avail_mipi_fmt`, and `struct alvium_avail_bayer` mirror hardware inquiry registers as bitfields.
- Dependencies/integration: depends on V4L2 CCI, controls, fwnode, subdev, regulator, and kernel bit helpers; the layout of `struct alvium_dev` matches the state populated and consumed by the `.c` driver.
- Risks/study notes: bitfield structs are used by type-punning raw register values in the `.c` file, so endianness/layout assumptions matter; `REG_BCRM_HEARTBEAT_RW` and GenCP registers are plain `CCI_REG*` rather than BCRM-relative, which explains the special address remap path.

## `sources/bpf-next/drivers/media/i2c/aptina-pll.c`
- Purpose: generic Aptina sensor PLL solver that computes `n`, `m`, and `p1` divisors/multipliers for a requested pixel clock under sensor-specific limits.
- Important symbols: `aptina_pll_calculate()` reduces the target ratio using `gcd()`, derives admissible multiplier-factor bounds (`mf_min`/`mf_max`), then searches even `p1` values and compatible multiplier factors satisfying internal/output clock constraints.
- Dependencies/integration: small helper library for sensor drivers; depends only on `struct device` for logging, math helpers (`gcd`, `DIV_ROUND_UP`, `roundup`), and the public types in `aptina-pll.h`.
- Risks/study notes: the solver mutates `pll->m` from a reduced ratio into the final multiplier, so callers must treat `struct aptina_pll` as in/out state; search favors the highest acceptable `p1` with the lowest admissible `mf`, which is part of the ABI behavior for consumers.

## `sources/bpf-next/drivers/media/i2c/aptina-pll.h`
- Purpose: public API contract for the Aptina PLL helper.
- Important symbols: `struct aptina_pll` carries input clocks plus output `n/m/p1`; `struct aptina_pll_limits` captures ext/internal/output clock and divider/multiplier bounds; `aptina_pll_calculate()` is the exported solver entry point.
- Dependencies/integration: intentionally minimal and sensor-driver-facing; no media types here beyond an opaque `struct device`.
- Study notes: the header makes the helper reusable across multiple Aptina/ON Semi drivers without embedding policy about register programming.

## `sources/bpf-next/drivers/media/i2c/ar0521.c`
- Purpose: V4L2 subdevice driver for the ON Semiconductor AR0521 MIPI CSI-2 sensor, including power sequencing, PLL setup, geometry programming, runtime PM, and user controls.
- Important symbols: `struct ar0521_dev` tracks format/lane/PLL state; `initial_regs[]` is the long sensor bring-up script; `ar0521_calc_pll()` and `ar0521_pll_config()` derive/write clock-tree registers; `ar0521_set_geometry()` programs crop/output size; `ar0521_s_ctrl()` maps V4L2 controls to sensor registers.
- Dependencies/integration: uses clocks, regulators, optional reset GPIO, fwnode endpoint parsing, media entity/subdev plumbing, and runtime PM; link frequency is fixed at `184000000`, with CSI lane count taken from firmware.
- Risks/study notes: `ar0521_pll_config()` builds `pll_regs[]` before calling `ar0521_calc_pll()`, so it can write stale PLL values; `ar0521_set_stream()` leaks a PM reference on early failures before the `goto err` path; the probe failure path labeled `disable:` calls `media_entity_cleanup()` and then falls through to a second cleanup; `ar0521_code_to_bpp()` only accepts `MEDIA_BUS_FMT_SGRBG8_1X8`, so format support is intentionally narrow.

## `sources/bpf-next/drivers/media/i2c/bt819.c`
- Purpose: legacy V4L2 I2C subdevice driver for Brooktree BT819A-family analog video decoders, handling standard detection, input routing, output enable, and basic picture controls.
- Important symbols: `struct bt819` caches 32 device registers plus norm/input/enable state; `timing_data[]` supplies PAL/NTSC geometry/scaling constants; `bt819_init()` writes the initial register script; `bt819_status()`, `bt819_s_std()`, and `bt819_s_routing()` implement core decoder behavior.
- Dependencies/integration: uses SMBus/raw I2C, legacy V4L2 subdev video ops, and `BT819_FIFO_RESET_*` notifications to coordinate with upstream capture hardware; exposes brightness/contrast/saturation/hue through a control handler.
- Risks/study notes: `bt819_init()` mutates a function-static init array, which is global mutable state across instances; probe does only a version-register check, not a more complete reset/ID flow; much of the behavior is datasheet-magic and legacy-notify driven rather than self-describing.

## `sources/bpf-next/drivers/media/i2c/bt856.c`
- Purpose: legacy driver for the Brooktree BT856A digital video encoder, mainly selecting standard and input source and programming a tiny register set.
- Important symbols: `BT856_REG_OFFSET`/`BT856_NR_REG` define the small cached register window; `bt856_init()` and `bt856_s_std_output()` toggle mode bits; `bt856_s_routing()` selects between decoder input, ZR36060 input, and color bars.
- Dependencies/integration: simple V4L2 subdev using SMBus byte writes only; no control handler or runtime PM; relies on higher-level glue to call core/video ops.
- Risks/study notes: probe does not identify the chip beyond successful bus access; initialization logic is duplicated in both `bt856_init()` and `bt856_probe()`; the code is register-bit oriented and legacy, with little validation beyond input enum checks.

## `sources/bpf-next/drivers/media/i2c/bt866.c`
- Purpose: legacy Brooktree BT866 digital video encoder driver with a minimal routing API and hardcoded initialization table.
- Important symbols: `struct bt866` maintains a full 256-byte register cache; `bt866_write()` retries failed raw I2C writes; `bt866_s_routing()` writes a preset register list and then toggles `CBSWAP`/`OSDBAR` based on input selection.
- Dependencies/integration: bare V4L2 subdev video ops, raw I2C writes, no controls, no PM, and no chip-detection logic in probe.
- Risks/study notes: `bt866_s_std_output()` comment says “Only PAL supported” but the code rejects non-NTSC, so either comment or logic is wrong; the init-loop condition `i < ARRAY_SIZE(init) / 2` combined with `i += 2` means only half the register pairs are written; this file looks especially bug-prone and under-validated.

## `sources/bpf-next/drivers/media/i2c/ccs-pll.c`
- Purpose: generic PLL calculator for MIPI CCS/SMIA/SMIA++ sensors, deriving front-end and back-end clock-tree parameters for VT and OP domains under a rich feature-flag model.
- Important symbols: `ccs_pll_calculate()` is the exported entry point; helpers such as `ccs_pll_calculate_op()`, `ccs_pll_calculate_vt()`, and `ccs_pll_calculate_vt_tree()` search divider/multiplier combinations; `check_fr_bounds()`, `check_bk_bounds()`, and `check_ext_bounds()` enforce sensor constraints; `CCS_PLL_FLAG_*` materially change the equations.
- Dependencies/integration: math-heavy helper shared by CCS-family sensor drivers; depends on `gcd`, `lcm`, V4L2-adjacent sensor configuration data from `ccs-pll.h`, and device debug logging; exported with `EXPORT_SYMBOL_GPL`.
- Risks/study notes: this is effectively ABI-critical clock math, and behavior changes with flags like `DUAL_PLL`, `NO_OP_CLOCKS`, `LANE_SPEED_MODEL`, and FIFO derating/overrating; visible omission: `ccs_pll_limits.min_ext_clk_freq_hz/max_ext_clk_freq_hz` are defined in the header but not explicitly checked here; integer arithmetic is dense and mostly `u32`, so correctness depends on expected sensor-frequency ranges.

## `sources/bpf-next/drivers/media/i2c/ccs-pll.h`
- Purpose: public definitions for the generic CCS PLL solver.
- Important symbols: bus-type and `CCS_PLL_FLAG_*` constants; `struct ccs_pll_branch_fr`/`_bk` for front/back clock-tree state; `struct ccs_pll` for full input/output configuration; `struct ccs_pll_limits` for sensor limits; `ccs_pll_calculate()` API.
- Dependencies/integration: shared by the generic CCS driver and any other sensor code that wants the helper; all solver behavior in `ccs-pll.c` is parameterized through these structs.
- Study notes: the header cleanly separates sensor limits from board/system inputs, making it useful as a standalone clock-planning abstraction for CSI-2 D-PHY and C-PHY devices.

## `sources/bpf-next/drivers/media/i2c/ccs/Kconfig`
- Purpose: Kconfig entry enabling the generic MIPI CCS/SMIA++/SMIA sensor driver.
- Important configuration: `config VIDEO_CCS` is `tristate`, depends on `HAVE_CLK`, and selects `V4L2_CCI_I2C` plus `VIDEO_CCS_PLL`.
- Integration role: ties the driver into kernel configuration and guarantees the CCI transport helper plus PLL helper are built when CCS support is enabled.
- Study notes: the help text positions this as a generic sensor framework rather than a single-sensor driver.

## `sources/bpf-next/drivers/media/i2c/ccs/Makefile`
- Purpose: build manifest for the CCS driver objects.
- Important configuration: `ccs-objs` aggregates `ccs-core.o`, `ccs-reg-access.o`, `ccs-quirk.o`, `ccs-limits.o`, and `ccs-data.o`; `obj-$(CONFIG_VIDEO_CCS) += ccs.o` builds the composite module/object.
- Dependencies/integration: `ccflags-y += -I $(srctree)/drivers/media/i2c` exposes shared local headers such as the PLL helper to this subdirectory build.
- Study notes: the split suggests a modular generic-sensor stack with separate core, register-access, quirk, limit, and data-description layers.
