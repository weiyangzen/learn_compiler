## `sources/bpf-next/drivers/media/i2c/ov13858.c`

- V4L2 I2C subdevice driver for the OmniVision `ov13858` CSI-2 raw Bayer sensor. The file is organized around static register tables, mode metadata (`struct ov13858_mode`), V4L2 control plumbing, and runtime PM driven stream start/stop.
- Important symbols and configuration:
  - Register/value helpers: `ov13858_read_reg()`, `ov13858_write_reg()`, `ov13858_write_regs()`, `ov13858_write_reg_list()`.
  - Mode tables: `supported_modes[]` with 4 fixed resolutions; link-rate tables in `link_freq_configs[]`.
  - State object `struct ov13858` stores current mode, V4L2 controls, pad, clock, mutex.
  - Timing/control constants cover chip ID, PLL setup, exposure/gain registers, VTS, test pattern, link frequency to pixel-rate conversion.
- Dependencies and framework integration:
  - Linux I2C + clk + ACPI + runtime PM.
  - V4L2 subdev, media entity, V4L2 controls, fwnode properties.
  - ACPI matching via `OVTID858`; probe requires a fixed 19.2 MHz external clock.
- Integration role:
  - `probe()` allocates state, verifies chip ID immediately, selects max-resolution default mode, initializes controls/media pad, registers a sensor subdevice, then enables runtime PM.
  - `set_pad_format()` selects nearest supported mode and updates read-only `link_freq`, `pixel_rate`, `hblank`, and dynamic `vblank` ranges.
  - `start_streaming()` performs software reset, writes PLL registers for selected link frequency, applies mode table, restores controls, then sets streaming mode.
- Risks and edge cases visible here:
  - Control writes are skipped unless the device is runtime-resumed; correctness therefore depends on `__v4l2_ctrl_handler_setup()` replaying all desired values at stream start.
  - `probe()` identifies the module before explicit runtime-PM bringup, relying on the comment that ACPI/I2C core has already powered it.
  - Link-frequency naming is slightly counterintuitive: `OV13858_LINK_FREQ_540MHZ` maps to the 1080 Mbps/lane register table and `OV13858_LINK_FREQ_270MHZ` maps to 540 Mbps/lane; this matches DDR math but is easy to misread.
  - No DT path is present; this driver is clearly ACPI-centric.
- Study notes:
  - This is a representative modern raw-sensor subdev driver using fixed register lists rather than computed timing.
  - Good places to trace behavior are `ov13858_set_ctrl()`, `ov13858_set_pad_format()`, and `ov13858_start_streaming()`.

## `sources/bpf-next/drivers/media/i2c/ov13b10.c`

- V4L2 I2C subdevice driver for OmniVision `ov13b10`, more featureful than `ov13858`: it supports 2-lane/4-lane hardware variants, reset GPIO and optional regulator power sequencing, flip controls, and ACPI runtime-PM aware probe.
- Important symbols and configuration:
  - Mode separation: `supported_4_lanes_modes[]` and `supported_2_lanes_modes[]`; selected dynamically by `ov13b10_check_hwcfg()`.
  - Link and pixel clock helpers: `link_freq_to_pixel_rate(f, lanes)`, single supported menu item `OV13B10_LINK_FREQ_560MHZ`.
  - Register programming uses shared helpers plus large static mode tables and one global MIPI data-rate table.
  - `struct ov13b10` tracks chosen mode list, current mode, data lane count, power resources, and an `identified` cache bit.
- Dependencies and integration:
  - Linux I2C, clk, GPIO, regulator, ACPI, runtime PM.
  - V4L2 subdev/pad/control APIs and `v4l2_fwnode_endpoint_alloc_parse()` for CSI-2 bus parsing.
  - ACPI IDs include multiple variants: `OVTIDB10`, `OVTI13B1`, `OMNI13B1`.
- Integration role:
  - `probe()` validates endpoint lane count and advertised link frequencies, acquires power resources, optionally powers the chip if ACPI reports D0, initializes controls, then registers the sensor.
  - Streaming path: resume power, identify chip if not already cached, software reset, write link-frequency table, write selected mode table, replay controls, enable stream.
  - Format negotiation uses nearest-size selection within the active lane-specific mode list and recomputes `pixel_rate`, `vblank`, `hblank`.
- Risks and edge cases:
  - In `ov13b10_set_ctrl()`, `V4L2_CID_HFLIP` and `V4L2_CID_VFLIP` call helpers but ignore their return values, so failures there will not propagate.
  - `ov13b10_set_ctrl_hflip()`/`_vflip()` adjust crop offsets by incrementing/decrementing current register values; behavior assumes repeated control replays are consistent and idempotent with the current sensor state.
  - Like other drivers here, control application during inactive runtime-PM periods is deferred until streaming starts.
  - Hardware-config validation is strict: unsupported lane count or missing required link frequency aborts probe.
- Study notes:
  - This file is a good example of bridging firmware endpoint description to sensor mode tables.
  - Compare `ov13b10_check_hwcfg()` with `ov13b10_init_controls()` and `ov13b10_start_streaming()` to see how bus topology changes exposed V4L2 capabilities.

## `sources/bpf-next/drivers/media/i2c/ov2640.c`

- Older-style OV2640 parallel/DVP camera driver using SMBus byte transactions, register-bank switching, and DSP/sensor register scripts rather than CSI-2 link-frequency abstractions.
- Important symbols and configuration:
  - Extensive banked register macros for DSP (`BANK_SEL_DSP`) and sensor (`BANK_SEL_SENS`) blocks.
  - Register scripts: `ov2640_init_regs`, per-size tables (`ov2640_qcif_regs` … `ov2640_uxga_regs`), and per-format tables (`ov2640_yuyv_regs`, `ov2640_rgb565_*`, etc.).
  - Resolution selection uses `struct ov2640_win_size`; format selection is stored as `cfmt_code`.
  - Controls are limited to `VFLIP`, `HFLIP`, and test pattern.
- Dependencies and integration:
  - Linux I2C/SMBus, optional clock/GPIO from DT, V4L2 subdev/media entity/control APIs.
  - Uses `media/v4l2-image-sizes.h` macros like `QCIF_WIDTH`, `UXGA_WIDTH`.
  - OF compatible string is `ovti,ov2640`; no runtime PM usage.
- Integration role:
  - `probe()` verifies SMBus byte-data support, acquires optional DT resources, initializes default SVGA/UYVY state, creates controls, probes sensor identity with explicit temporary power-up, then registers the subdevice.
  - `ov2640_set_params()` is the central hardware programming routine: reset sensor, write full init script, apply size preamble + size script, apply format preamble + format script, then fix `CTRL0_VFIRST` for YVYU/VYUY ordering.
  - `s_stream()` only reprograms hardware when transitioning from stopped to started, then replays controls.
- Risks and edge cases:
  - Power management is manual reference counting via `power_count`; no runtime PM, so host-driver coordination matters.
  - `ov2640_set_fmt()` rejects active format changes while streaming with `-EBUSY`, but try/active state handling is otherwise straightforward.
  - `ov2640_select_win()` chooses the nearest higher supported resolution, not nearest absolute size; callers expecting down-rounding need to know this.
  - Only a single crop region is exposed: the whole UXGA sensor bounds.
- Study notes:
  - This is a classic script-driven sensor driver with bank switching and DVP pixel-format programming.
  - Good comparison points against newer drivers are absence of runtime PM, absence of CSI-2 endpoint parsing, and use of explicit format-specific hardware scripts.

## `sources/bpf-next/drivers/media/i2c/ov2659.c`

- OV2659 CMOS image sensor driver for a platform-data / OF-parsed-link-frequency environment. It supports multiple DVP output resolutions and several bus formats, plus runtime PM and calculated PLL setup.
- Important symbols and configuration:
  - Large register tables for sensor init plus per-resolution tables (`ov2659_qvga` … `ov2659_uxga`).
  - Pixel formats are described by `struct ov2659_pixfmt`; bus-format to register mapping includes YUYV/UYVY, RGB565, and raw `SBGGR8`.
  - `ov2659_pll_calc_params()` computes approximate PLL register values from `pdata->link_frequency` and current `xvclk_frequency` by brute-force search over `ctrl1[]`, `ctrl3[]`, and multiplier range.
  - State struct keeps current frame size, chosen format table, PLL parameters, and a `link_frequency` V4L2 control.
- Dependencies and integration:
  - Linux I2C, runtime PM, clk, optional GPIOs.
  - V4L2 subdev/control/fwnode APIs and external `media/i2c/ov2659.h` platform-data definition.
  - OF path only extracts the first endpoint link frequency; if OF is absent, legacy `platform_data` is used.
- Integration role:
  - `probe()` requires platform data/link frequency, gets clock and GPIOs, creates controls, powers the sensor for detection, computes PLL params, registers the subdevice, then enables runtime PM.
  - `set_fmt()` updates in-memory frame size and format, and also updates the `link_frequency` control value based on whether the selected format is raw Bayer or not.
  - `s_stream()` resumes runtime PM, re-initializes the chip, applies PLL, frame-size, and format tables, and toggles software standby.
- Risks and edge cases:
  - `ov2659_pll_calc_params()` uses `delta = actual - desired; delta = abs(delta);` on unsigned `u32`; underflow before `abs()` is suspicious and can distort the search when `actual < desired`.
  - The control named `link_frequency` actually exposes `V4L2_CID_PIXEL_RATE`, so naming in code is misleading.
  - `ov2659_s_ctrl()` returns directly from `ov2659_set_test_pattern()` without the matching `pm_runtime_put()`, leaking a runtime-PM reference on that path.
  - `enum_frame_sizes()` accepts any known format code but rewrites `fse->code` to the last matched/default format, which is unusual.
- Study notes:
  - This file mixes older conventions (platform data, DVP-like format tables) with newer runtime-PM and V4L2-subdev-state APIs.
  - The PLL search logic and PM-reference bug are the most important audit points.

## `sources/bpf-next/drivers/media/i2c/ov2680.c`

- Modern OV2680 CSI-2 raw Bayer driver built on `regmap` + V4L2 CCI helpers, with crop-aware mode calculation, binning support, runtime PM, and explicit regulator/clock sequencing.
- Important symbols and configuration:
  - `struct ov2680_mode` stores current crop, output format, frame interval, binning flag, and computed sensor window/timing values.
  - Global tuning script `ov2680_global_setting[]` plus register macros defined through `CCI_REG*`.
  - Clock/link model is derived from `xvclk` choice (`19.2 MHz` or `24 MHz`) and `ov2680_pll_multipliers[]`, producing one supported `link_freq[0]` and `pixel_rate`.
  - Controls include exposure, gain, v/h flip, test pattern, link frequency, pixel rate, hblank, vblank.
- Dependencies and integration:
  - Linux I2C, regmap, regulator bulk API, GPIO, runtime PM/autosuspend.
  - V4L2 CCI, subdev state API, fwnode endpoint parsing for CSI-2 D-PHY link-frequency validation.
  - Supports both OF and ACPI IDs.
- Integration role:
  - `probe()` parses endpoint and clock configuration, initializes default crop/output mode, powers the chip to verify ID, sets runtime PM active, registers the V4L2 sensor, and then enables autosuspend.
  - The mode path is dynamic: `set_selection()` changes crop, `set_fmt()` clamps requested output size within crop bounds, `ov2680_calc_mode()` decides full-resolution vs binned readout, and `ov2680_set_mode()` writes the derived window/timing registers.
  - `stream_enable()` programs PLL multiplier, writes the global tuning sequence, writes computed mode registers, restores controls, then sets stream on.
- Risks and edge cases:
  - `ov2680_power_on()` issues a soft reset via CCI only when no powerdown GPIO exists; with GPIO-controlled reset, behavior differs materially.
  - `set_vflip()`/`set_hflip()` refuse changes while streaming and also mutate Bayer order reporting, so userspace must renegotiate format if flips change.
  - `enum_mbus_code()` returns only the current Bayer order, not a fixed list of four possible flipped orders; this is intentional but can surprise generic enumeration code.
  - `resume()` disables streaming and clears `is_streaming` on failure, which is safe but makes resume failure visibly destructive.
- Study notes:
  - This is the cleanest example here of a crop-aware raw-sensor driver using active-state APIs.
  - Focus on `ov2680_calc_mode()`, `ov2680_set_selection()`, and `ov2680_s_ctrl()` to understand dynamic mode derivation and control-dependent Bayer order.

## `sources/bpf-next/drivers/media/i2c/ov2685.c`

- Simpler OV2685 CSI-2 raw sensor driver with one hard-coded 1600x1200 mode, runtime PM, regulator/reset sequencing, and a workaround that preloads mode registers during power-on.
- Important symbols and configuration:
  - One mode only: `supported_modes[0]` referencing `ov2685_1600x1200_regs`.
  - Raw register access is manual I2C big-endian address/value encoding via `ov2685_write_reg()` / `ov2685_read_reg()`.
  - Controls: read-only link frequency/pixel rate/hblank plus writable vblank, exposure, analogue gain, test pattern.
  - Test-pattern mapping is explicit via `ov2685_test_pattern_val[]`.
- Dependencies and integration:
  - Linux I2C, clk, regulator bulk, reset GPIO, runtime PM.
  - V4L2 async subdev registration and fwnode property import.
  - OF matching only (`ovti,ov2685`).
- Integration role:
  - `probe()` sets the fixed mode, validates the 24 MHz clock expectation, acquires reset and regulators, initializes controls, powers the sensor, checks chip ID, then registers the subdevice and enables runtime PM.
  - `s_stream()` just resumes power, replays all controls, and flips `REG_SC_CTRL_MODE` between standby and streaming.
  - Crop/selection support is read-only and fixed to the single analog crop rectangle.
- Risks and edge cases:
  - `__ov2685_power_on()` writes the full mode register table during power-up as a documented workaround for “messy data after reset”; this is unusual coupling between power sequencing and mode programming.
  - `set_fmt()` ignores the requested format entirely because only one mode/code exists; userspace gets clamped silently.
  - `set_selection` is wired to `ov2685_get_selection`, so crop setting is effectively read-only despite the pad op existing.
  - Runtime-PM control replay assumes the preloaded mode registers remain correct until streaming.
- Study notes:
  - This file is useful as a minimal pattern for fixed-mode sensors.
  - The power-on workaround is the main detail worth remembering when comparing it to cleaner stream-time programming in other drivers.

## `sources/bpf-next/drivers/media/i2c/ov2732.c`

- Recent OV2732 CSI-2 raw Bayer driver using V4L2 CCI, runtime PM autosuspend, subdev stream helpers (`enable_streams` / `disable_streams`), and a single 1920x1080 mode.
- Important symbols and configuration:
  - Fixed bus model: 2 lanes, 10 bits/sample, default link frequency `360 MHz`, computed pixel rate macro.
  - Common initialization table `ov2732_common_regs[]`; the active mode list contains one `supported_modes[]` entry with `vts = 1184`.
  - Controls include analogue gain, digital gain, exposure, vblank, fixed hblank, fixed link frequency/pixel rate, and a richer test-pattern menu.
  - GPIO powerdown/reset and three regulators are mandatory/expected in the power sequence logic.
- Dependencies and integration:
  - Linux I2C, clk, regulator bulk, GPIO, runtime PM.
  - V4L2 CCI, subdev state/fwnode/device property APIs.
  - OF-only matching in this file.
- Integration role:
  - `probe()` parses endpoint and enforces exactly 2 CSI-2 lanes, checks 24 MHz `xvclk`, powers on the device, identifies the chip, initializes controls, finalizes and registers the subdevice, then enables runtime PM autosuspend.
  - Streaming uses `enable_streams()` rather than a custom `.s_stream`: runtime resume, force standby, write common registers, restore control values, then enter streaming mode.
  - `set_fmt()` updates active-state format and adjusts `vblank` range for the single fixed mode.
- Risks and edge cases:
  - Function name typo `ov2632_probe_dt()` is harmless locally but easy to trip over in searches/review.
  - `enable_streams()` never writes per-mode geometry registers because only one mode exists; extending this driver to multiple modes will need extra plumbing.
  - Probe powers on the device before runtime PM is enabled, then explicitly marks PM active; sequencing is correct but easy to break during refactors.
  - No mutex is visible around control state itself; the driver relies on the V4L2 control handler lock/state APIs instead.
- Study notes:
  - This is a good example of the newer multi-stream subdev API style even though only one stream exists.
  - Key functions for understanding behavior are `ov2732_enable_streams()`, `ov2732_set_ctrl()`, and `ov2732_init_controls()`.

## `sources/bpf-next/drivers/media/i2c/ov2735.c`

- Newer OV2735 CSI-2 raw Bayer driver using paged CCI register access, runtime PM, subdev active-state APIs, and explicit PLL programming for a single 1920x1080 mode.
- Important symbols and configuration:
  - Page-aware register macros `OV2735_PAGE_REG8/16()` store the register page in CCI private bits; `ov2735_page_access()` updates page select lazily before each access.
  - Mode/config data: one `supported_modes[]` entry, one supported link frequency (`420 MHz`), one PLL config in `pll_configs[]`.
  - Controls: pixel rate, read-only link frequency, hblank, vblank, exposure, analogue gain, test pattern.
  - Static common register script `ov2735_common_regs[]` covers clock/timing/analog/MIPI/BLC tuning.
- Dependencies and integration:
  - Linux I2C, regulator bulk, GPIO reset/enable, runtime PM.
  - V4L2 CCI, subdev state API, fwnode endpoint parsing, media bus raw Bayer.
  - OF matching only (`ovti,ov2735`).
- Integration role:
  - `probe()` initializes CCI regmap, page-lock state, clock, regulators, endpoint config, GPIOs, powers on the chip, verifies chip ID, initializes controls, finalizes/registers the subdevice, and transitions runtime PM to active+enabled.
  - Streaming path: runtime resume, program PLL, write common register script, write frame geometry from active state (`ov2735_set_framefmt()`), replay controls, then set stream on.
  - Active state carries both format and crop; `set_pad_format()` selects the nearest mode and resets crop to that mode’s crop rectangle.
- Risks and edge cases:
  - The custom page-switch layer is correctness-critical; any direct `cci_read/write` bypass would desynchronize `current_page`.
  - `hblank` is created writable and `ov2735_set_ctrl()` writes it to hardware, but `ov2735_set_framing_limits()` constrains it to a single fixed value for the only mode, so it is effectively not tunable.
  - `ov2735_enable_test_pattern()` only recognizes patterns `0` and `1`, matching the menu, but the register mask names (`ENABLE`/`DISABLE`) imply bitwise behavior rather than full register-value semantics.
  - Remove path does not explicitly power off; it relies on managed runtime-PM/device-lifecycle behavior after unregister.
- Study notes:
  - The page-based CCI abstraction is the standout implementation detail here.
  - For review, focus on `ov2735_page_access()`, `ov2735_set_pll_ctrl()`, and how active-state crop/format is converted into register writes in `ov2735_set_framefmt()`.
