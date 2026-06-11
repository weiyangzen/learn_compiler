## `sources/bpf-next/drivers/media/i2c/et8ek8/et8ek8_mode.c`
- Purpose: data-only mode table for the ET8EK8 sensor, encoding one power-on sequence plus multiple capture modes with timing, frame geometry, bus format, and register writes.
- Key symbols/config: each `static struct et8ek8_reglist` bundles `.type`, an `et8ek8_mode` descriptor, and a sentinel-terminated `.regs` list; `meta_reglist` exposes version `"V14 03-June-2008"` and manifest-order pointers to all modes.
- Dependencies/integration: depends on `et8ek8_reg.h` types/constants and V4L2 media-bus format macros; this file is clearly meant to be consumed by a separate runtime driver via the exported `meta_reglist`.
- Risks: heavy reliance on magic register values and comments rather than named bitfields; mode correctness depends on register ordering (`"Need to set firstly"`); several modes mix raw 10-bit and DPCM8 bus formats, so caller selection must match receiver capabilities exactly.
- Study notes: the timing comments are the real map here, tying register sets to PLL/SPCK/CCP2/HCOUNT/VCOUNT choices; `max_exp` tracks frame height minus margin; `0x125D`/`0x125E`/`0x1263` appear central to output path selection.

## `sources/bpf-next/drivers/media/i2c/et8ek8/et8ek8_reg.h`
- Purpose: shared ABI header for ET8EK8 register programming and mode metadata.
- Key symbols/config: `struct et8ek8_mode` carries sensor windowing, output dimensions, pixel clock, frame interval, exposure cap, bus format, and sensitivity; `struct et8ek8_reg` models typed register operations; `struct et8ek8_reglist` and `struct et8ek8_meta_reglist` define the table format used by `et8ek8_mode.c`.
- Dependencies/integration: pulls in Linux I2C/V4L2 core types and forward-declares V4L2 pad-format helpers; `extern struct et8ek8_meta_reglist meta_reglist;` is the bridge between static tables and the runtime driver.
- Risks: flexible-array members plus sentinel termination mean callers must stop on `ET8EK8_REG_TERM` / `NULL` correctly; the `type` field is open-coded integers, so misuse is easy if producer and consumer diverge.
- Study notes: the important contract is not register addresses but list semantics: `ET8EK8_REGLIST_POWERON`, `ET8EK8_REGLIST_MODE`, and feature toggles like `LSC`/`ANR` encode how a driver should classify and apply each list.

## `sources/bpf-next/drivers/media/i2c/gc0308.c`
- Purpose: complete V4L2 subdevice driver for the GalaxyCore GC0308 parallel-output sensor, handling power, register setup, format/frame-size selection, controls, and stream start/stop.
- Key symbols/config: `gc0308_regmap_config` uses regmap paging through selector register `0xfe`; `sensor_default_regs` is the large sensor bring-up table; supported formats are YUV/RGB packed bus codes in `gc0308_formats[]`; supported sizes are fixed subsampled presets in `gc0308_frame_sizes[]`; runtime state lives in `struct gc0308`.
- Dependencies/integration: uses regulator, clock, GPIO, regmap, CCI helpers, V4L2 controls/subdev APIs, and DT/fwnode parallel-bus parsing; it registers a single source pad and applies board HSYNC/VSYNC polarity to `GC0308_SYNC_MODE`.
- Risks: the driver rewrites a long undocumented default table on every stream start; `gc0308_stop_stream()` only drops runtime PM and does not send an explicit sensor stream-off register; clock mismatch from 24 MHz only warns, so timing may be wrong on misdescribed hardware.
- Study notes: control handling is compact and table-driven where possible (`exposure`, AWB presets, color effects, power-line frequency); blanking uses split high/low packing via `GC0308_VB_HB`; window size is effectively fixed and output resolution comes from subsampling/crop registers rather than arbitrary scaling.

## `sources/bpf-next/drivers/media/i2c/gc0310.c`
- Purpose: V4L2 subdevice driver for the GC0310 VGA sensor over 1-lane CSI-2, exposing one fixed raw Bayer mode with a small control set.
- Key symbols/config: `gc0310_reset_register[]` is the full initialization script, `gc0310_VGA_30fps[]` is the mode-specific delta, `GC0310_PIXELRATE`/`GC0310_LINK_FREQ`/`GC0310_MCLK_FREQ` define the static timing model, and `struct gc0310_device` stores controls for exposure, gain, blanking, link frequency, and pixel rate.
- Dependencies/integration: uses CCI/regmap, GPIOs, runtime PM, V4L2 fwnode parsing, and the newer pad `enable_streams`/`disable_streams` flow while video `.s_stream` delegates through `v4l2_subdev_s_stream_helper`.
- Risks: the driver assumes exactly one format and one resolution, so all pad ops are mostly validators; power sequencing is GPIO-only, with no local regulator/clock ownership; the gain mapping is inherited from an old driver and the comment explicitly questions its digital-gain behavior.
- Study notes: hardware config validation is strict and useful to read first: 19.2 MHz clock, one CSI-2 lane, and one exact link frequency; `V4L2_CID_VBLANK` dynamically expands the valid exposure range, which is the main live dependency between controls.

## `sources/bpf-next/drivers/media/i2c/gc05a2.c`
- Purpose: raw 10-bit CSI-2 driver for the GalaxyCore GC05A2 with two modes: full-resolution 2592x1944 and 1280x720.
- Key symbols/config: `mode_table_common[]` is the shared bring-up script, `mode_2592x1944[]` and `mode_1280x720[]` are per-mode overrides, `gc05a2_modes[]` defines geometry plus `hts/vts`, and `gc05a2_set_ctrl()` programs exposure, analogue gain, frame length, flips, and test patterns.
- Dependencies/integration: uses `devm_cci_regmap_init_i2c(client, 16)` for 16-bit register addressing, sensor-clock helpers, bulk regulators, GPIO reset, fwnode CSI-2 endpoint parsing, runtime PM, and V4L2 subdev/control infrastructure.
- Risks: chip identification is deferred until first stream (`gc05a2_identify_module()` is called from `gc05a2_start_streaming()`), so a bad binding may probe successfully and fail later; parsed `link_freq_bitmap` is stored but not used to mask or select control entries; register tables are large opaque blobs with minimal symbolic decoding.
- Study notes: mode switching is mostly a control-range exercise: `gc05a2_update_cur_mode_controls()` recomputes `vblank`, fixed `hblank`, and max exposure from `vts`; the test-pattern mapping is not linear and is worth checking before assuming menu index equals register value.

## `sources/bpf-next/drivers/media/i2c/gc08a3.c`
- Purpose: raw 10-bit CSI-2 driver for the GalaxyCore GC08A3 with 3264x2448@30 and 1920x1080@60 modes.
- Key symbols/config: like GC05A2, it is organized around `mode_table_common[]`, per-mode register lists, `gc08a3_modes[]`, and a control path that updates exposure, analogue gain, frame length, flips, and test pattern state.
- Dependencies/integration: uses 16-bit CCI regmap addressing, legacy sensor clock helper, bulk regulators, reset GPIO, DT endpoint parsing, runtime PM, and V4L2 subdev/pad/control APIs; the sensor is identified during probe, not lazily.
- Risks: `link_freq_bitmap` is parsed but not used to constrain the control menu; the long register scripts are largely raw magic values; test-pattern encoding is custom and partially sparse, so menu/reg mismatches are easy if modified carelessly.
- Study notes: this file is structurally very close to `gc05a2.c`, so comparative reading is useful; the main behavioral differences are 4 CSI-2 lanes, different Bayer order (`MEDIA_BUS_FMT_SRGGB10_1X10`), and earlier chip-ID validation in `probe()`.

## `sources/bpf-next/drivers/media/i2c/gc2145.c`
- Purpose: multi-format GC2145 driver supporting three frame sizes and both processed YUV/RGB565 output and RAW8 Bayer output over 2-lane CSI-2.
- Key symbols/config: `supported_modes[]` combines mode register sequences, crop windows, timing defaults, pixel rates, and link-frequency indices; `supported_formats[]` maps MBUS codes to CSI-2 data type, sensor output format, and Bayer row/column switch flags; `gc2145_common_regs[]` and `gc2145_common_mipi_regs[]` handle the heavy sensor and D-PHY setup.
- Dependencies/integration: uses V4L2 subdev state/crop APIs, runtime PM, sensor clock/regulators/GPIOs, CCI regmap, CSI-2 datatype constants, and strict DT validation requiring two lanes and three exact link frequencies.
- Risks: `gc2145_update_pad_format()` ignores its `colorspace` argument and always reports `V4L2_COLORSPACE_SRGB`, which is suspicious for RAW modes; `gc2145_config_mipi_mode()` unconditionally sets `GC2145_CSI2_MODE_RAW8`, so that bit’s meaning should be rechecked against the datasheet before format work; exposure/gain are initialized in tables but not exposed as controls.
- Study notes: the format path is the distinctive part of this driver: after generic mode setup, it patches output packing, byte-order switching, Bayer row/column swapping, then recomputes MIPI LWC/FIFO parameters from the active format and width.

## `sources/bpf-next/drivers/media/i2c/hi556.c`
- Purpose: Hynix HI556 raw 10-bit CSI-2 driver with four fixed modes, custom I2C register access helpers, and runtime PM integration aimed at ACPI systems.
- Key symbols/config: `mipi_data_rate_874mbps[]` is a large firmware-like PLL/init script for the only supported link frequency; `supported_modes[]` defines full-res and cropped/binned variants with per-mode register tables, crop rectangles, `fll`, and `llp`; controls cover analogue gain, digital gain, exposure, vblank, and test pattern.
- Dependencies/integration: uses manual `i2c_transfer`/`i2c_master_send` instead of regmap, V4L2 subdev/control APIs, fwnode CSI-2 parsing, regulators, sensor clock, optional reset GPIO, ACPI D0-state probing, and runtime PM callbacks `hi556_suspend()`/`hi556_resume()`.
- Risks: `hi556_remove()` disables runtime PM but does not explicitly power the device down if still active; pad-format assignment only sets width/height/code/field, leaving colorspace metadata implicit; all register-list writes assume 16-bit values, so list contents and helper semantics must stay aligned.
- Study notes: mode selection updates `link_freq`, `pixel_rate`, `vblank`, and fixed `hblank` together, so the control/model coupling is straightforward; identification is cached via `identified`, with eager probe-time detection only when ACPI reports the device already in D0.
