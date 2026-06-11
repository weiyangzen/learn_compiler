## `sources/bpf-next/drivers/media/i2c/tea6420.c`
- Purpose: minimal V4L2 I2C subdev for the SGS Thomson `tea6420` audio matrix; it exposes only `.s_routing`, so higher layers drive input/output/gain selection through routing calls rather than dedicated controls.
- Important symbols/config: `tea6420_s_routing()` encodes output in bits 7:5, input in bits 2:0, and maps gain `0/2/4/6` dB to the chip’s inverted gain field; `probe()` requires `I2C_FUNC_SMBUS_WRITE_BYTE`, initializes the subdev, and mutes all 4 outputs by routing input `6` to outputs `1..4`.
- Dependencies/integration/risks: depends on V4L2 subdev helpers and raw SMBus byte writes; the API packs gain into the upper nibble of the `o` argument, which is non-obvious and tied to `tea6420.h`; `config` is unused, and probe sums multiple routing return codes, so the first exact failing output is lost.

## `sources/bpf-next/drivers/media/i2c/tea6420.h`
- Purpose: tiny companion header that defines the routing ABI expected by `tea6420.c`.
- Important symbols/config: `TEA6420_OUTPUT1..4`, `TEA6420_INPUT1..6`, and `TEA6420_GAIN0/2/4/6`, where gain constants are meant to be ORed into the output argument passed to `.s_routing`.
- Study notes/risks: the comments label “input pins” above `OUTPUT*` and “output pins” above `INPUT*`, which is easy to misread; this header is really a call-site encoding contract, not a hardware register map.

## `sources/bpf-next/drivers/media/i2c/thp7312.c`
- Purpose: full THine `THP7312` MIPI camera subdev driver, covering DT parsing, power/reset, runtime PM, mode negotiation, V4L2 controls, and an alternate firmware-upload path when booted in `THP7312_BOOT_MODE_2WIRE_SLAVE`.
- Important symbols/config: `thp7312_mode_info_data[]` and `thp7312_find_mode()/find_rate()` define supported sizes/FPS/link frequencies; `thp7312_map_data_lanes()` and `thp7312_set_mipi_lanes()` translate CSI-2 `data-lanes` into device-specific remap registers; `thp7312_set_focus()` implements the documented focus FSM; `thp7312_init_controls()` builds standard/custom controls, including custom IDs from `<uapi/linux/thp7312.h>`.
- Dependencies/integration/risks: depends on CCI regmap, V4L2 async/subdev/ctrls/fwnode, regulators/clk/gpio, runtime PM, and firmware-upload APIs; DT expects a main endpoint plus a `sensors` child tree with `thine,model` and `data-lanes`; visible sharp edges include `focus_absolute` max using `ARRAY_SIZE(...)` instead of `ARRAY_SIZE(...) - 1` before indexing `thp7312_focus_values[]`, and firmware write sizing looks off-by-one because callers pass `size - 1` into `thp7312_fw_write_to_flash()`, which subtracts 1 again when encoding the command.

## `sources/bpf-next/drivers/media/i2c/ths7303.c`
- Purpose: V4L2 subdev for the TI `THS7303/7353` video amplifier, mainly selecting analog filter mode per channel based on SD standard or BT timings/pixel clock.
- Important symbols/config: `ths7303_state` keeps current `v4l2_bt_timings`, `std_id`, and stream state; `ths7303_setval()` programs all 3 channels from platform data (`ths7303_platform_data`) plus one of five `ths7303_filter_mode` values; `ths7303_config()` chooses the filter from `pixelclock` thresholds when streaming.
- Dependencies/integration/risks: depends on platform data from `<media/i2c/ths7303.h>` and V4L2 video/pad ops; there is no DT parsing here; the non-streaming path does read-modify-write without checking read failures, so negative SMBus reads can be silently folded into register values.

## `sources/bpf-next/drivers/media/i2c/ths8200.c`
- Purpose: TI `THS8200` video encoder subdev that takes V4L2 DV timings and programs the encoder’s timing generator/registers for output.
- Important symbols/config: `ths8200_timings_cap` advertises progressive BT timings; `ths8200_core_init()` sets baseline clock/data-path mode; `ths8200_setup()` computes and writes a large set of DTG1/DTG2 timing registers from `struct v4l2_bt_timings`; `ths8200_s_power()` and `ths8200_s_stream()` drive reset/power bits in `THS8200_CHIP_CTL`.
- Dependencies/integration/risks: integrates through V4L2 async registration and pad DV-timing ops, using register offsets from `ths8200_regs.h`; many register updates use `ths8200_write_and_or()` with no read error handling, and the setup path is much more clearly tuned for progressive formats than interlaced ones despite some generic naming.

## `sources/bpf-next/drivers/media/i2c/ths8200_regs.h`
- Purpose: register-offset header for `ths8200.c`; it is the hardware map that makes the encoder programming readable.
- Important symbols/config: defines all `THS8200_*` register addresses used by probe, status logging, core init, and timing-generator setup.
- Study notes/risks: this header is mostly offsets, not bitfield documentation, so the C file still carries many magic masks; `THS8200_CSM_MULT_RCR_LSB` is defined twice with the same value (`0x4e`), which is harmless to the compiler but signals maintenance drift.

## `sources/bpf-next/drivers/media/i2c/tlv320aic23b.c`
- Purpose: very small V4L2 audio subdev for the TI `TLV320AIC23B` codec, exposing sample-rate selection and mute.
- Important symbols/config: `tlv320aic23b_write()` packs the codec’s 9-bit register/value protocol into SMBus byte writes; `tlv320aic23b_s_clock_freq()` supports only `32/44.1/48 kHz`; probe hard-resets the codec, sets 24-bit left-justified master mode, enables the digital interface, and registers `V4L2_CID_AUDIO_MUTE`.
- Dependencies/integration/risks: depends on V4L2 audio/core ops and SMBus byte-data I/O; initialization writes ignore errors, and mute handling is simplistic: register `0` is used both for muting and restoring a fixed `+3 dB` gain rather than preserving previous gain state.

## `sources/bpf-next/drivers/media/i2c/tvaudio.c`
- Purpose: generic multi-chip TV-audio decoder / audio-mux driver; one source file embeds chip-specific logic for many legacy parts and wraps them behind a common V4L2 subdev/control/tuner interface.
- Important symbols/config: `CHIPDESC` is the core descriptor table entry (address range, capabilities, init sequence, control mapping, callbacks); `CHIPSTATE` stores shadow registers, V4L2 controls, current mode/input, and an async mode-check thread; `chiplist[]` maps concrete chips like `tda9840`, `tda9874a`, `tda9875`, `tea63xx/6420`, `tda8425`, `pic16c54`, `ta8874z` to shared logic.
- Dependencies/integration/risks: integrates via a fake single I2C ID (`"tvaudio"`) and runtime chip detection by address plus `checkit()`; heavy use of module parameters controls which chip families are probed; notable risks are global mutable per-chip state (`tda9874a_*`) shared across devices, mutation of global `desc->flags` during probe, and the explicit `FIXME` that shadow register updates in `chip_cmd()` are not fully trustworthy.

## `sources/bpf-next/drivers/media/i2c/tvp514x.c`
- Purpose: TI `TVP5146/47` analog video decoder subdev with register-cache based configuration, input/output routing, standard detection, basic picture controls, and pad-format exposure.
- Important symbols/config: `tvp514x_decoder` caches the register image plus active standard/format/routing; `tvp514x_reg_list_default[]` is the default register script; `tvp514x_detect()` validates chip IDs; `tvp514x_s_stream()` runs chip-specific power-on init sequences from `i2c_device_id`/OF match data and then writes the cached configuration; `tvp514x_s_std()`, `tvp514x_querystd()`, and `tvp514x_s_routing()` are the main video-facing entry points.
- Dependencies/integration/risks: depends on platform data or OF endpoint parsing for signal polarities, external enums/structs from `<media/i2c/tvp514x.h>`, and register definitions in `tvp514x_regs.h`; visible issues include `tvp514x_querystd()` doing `*std_id &= ...` instead of assigning the detected standard, and the AUTOGAIN control caching `0/1` into `tvp514x_regs[REG_AFE_GAIN_CTRL].val` even though hardware receives `0x0f/0x0c`, so cache and hardware diverge.

## `sources/bpf-next/drivers/media/i2c/tvp514x_regs.h`
- Purpose: register, token, and bit-definition header for the `tvp514x` decoder family.
- Important symbols/config: defines the whole register space (`REG_*`), chip ID constants, video-standard encoding bits, status-lock bits, and the `struct tvp514x_reg` script format with `TOK_WRITE/TOK_TERM/TOK_DELAY/TOK_SKIP`.
- Study notes/risks: this header is effectively part of the driver’s configuration DSL, since init/power sequences are arrays of `struct tvp514x_reg`; the driver indexes the cached register array by raw register number, so the one-register-per-slot assumption in this header is part of its ABI.
