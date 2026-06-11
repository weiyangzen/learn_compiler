## `sources/bpf-next/drivers/media/usb/gspca/m5602/m5602_core.c`
- Purpose: central ALi `m5602` bridge driver for gspca; owns USB IDs, bridge/sensor I2C transport, sensor probing order, stream start/stop hooks, and packet framing.
- Important symbols/config: module params `force_sensor`, `dump_bridge`, `dump_sensor`; USB ID table for `0402:5602`; `sensor_urb_skeleton` / `bridge_urb_skeleton`; `m5602_read_bridge()`, `m5602_write_bridge()`, `m5602_read_sensor()`, `m5602_write_sensor()`, `m5602_probe_sensor()`, `sd_desc`.
- Dependencies/integration: depends on gspca core, USB control transfers, and per-sensor descriptors from the included sensor headers. This is the shared transport layer every sensor backend uses.
- Risks: `m5602_wait_for_i2c()` busy-waits with no explicit timeout beyond read errors; 1-byte sensor reads have a visible `FIXME` for `po1030`; `m5602_dump_bridge()` is explicitly destructive until power-cycle; `m5602_start_transfer()` calls `sd->sensor->start(sd)` without checking its return value.
- Study notes: the frame parser expects headers like `ff xx xx xx ff ff`; sensor probing order is fixed and determines which backend wins on ambiguous hardware.

## `sources/bpf-next/drivers/media/usb/gspca/m5602/m5602_mt9m111.c`
- Purpose: MT9M111 sensor backend, with bridge/sensor init scripts, one raw Bayer VGA mode, and V4L2 controls for white balance, gain, and flip.
- Important symbols/config: `preinit_mt9m111`, `init_mt9m111`, `start_mt9m111`; mode table is `640x480` `V4L2_PIX_FMT_SBGGR8`; probe checks `MT9M111_SC_CHIPVER == 0x143a`; custom `M5602_V4L2_CID_GREEN_BALANCE`.
- Dependencies/integration: uses `m5602_*` transport helpers plus V4L2 control clustering; selected by `m5602_probe_sensor()` and then drives sync programming in `mt9m111_start()`.
- Risks: `mt9m111_init()` accumulates `err` but returns `0`, hiding init failures; `mt9m111_s_ctrl()` only switches on auto-WB, gain, and HFLIP, so direct manual red/green/blue or VFLIP control events would hit `-EINVAL`; register dumps are invasive and page-map sensitive.
- Study notes: gain encoding is nontrivial and built from thresholded bit packing around `INITIAL_MAX_GAIN`; flip logic programs context-B read mode and skip factors.

## `sources/bpf-next/drivers/media/usb/gspca/m5602/m5602_mt9m111.h`
- Purpose: symbolic register map, bitfields, defaults, and static sensor descriptor for MT9M111.
- Important symbols/config: page IDs (`SENSOR_CORE`, `COLORPIPE`, `CAMERA_CONTROL`), reset/standby bits, read-mode skip bits, default gains, `mt9m111` descriptor with `i2c_slave_id = 0xba` and `i2c_regW = 2`.
- Dependencies/integration: included by the `.c` backend and built on `m5602_sensor.h`.
- Risks: several macros reuse bit positions for different semantic contexts, so edits must respect page/register meaning rather than macro names alone.
- Study notes: this header is the decoding key for the large init tables in `m5602_mt9m111.c`.

## `sources/bpf-next/drivers/media/usb/gspca/m5602/m5602_ov7660.c`
- Purpose: OV7660 sensor backend with scripted probe/init, one Bayer VGA mode, and basic auto/manual exposure/gain/WB plus flip control plumbing.
- Important symbols/config: `preinit_ov7660`, `init_ov7660`; probe reads `OV7660_PID` / `OV7660_VER` expecting `0x76` / `0x60`; mode table exposes only `640x480`; `ov7660_start()` / `ov7660_stop()` are no-ops.
- Dependencies/integration: uses `m5602_write_bridge()` and `m5602_write_sensor()` for all setup; V4L2 controls cluster autogain with gain and H/V flip together.
- Risks: `ov7660_s_ctrl()` does not handle `V4L2_CID_GAIN` or `V4L2_CID_VFLIP` directly, so follower/manual control updates may fail; start/stop do nothing, so stream behavior relies on prior init plus core bridge start; dump logic intentionally writes every register to test writability.
- Study notes: repeated bridge GPIO/clock sequences suggest fragile sensor power/timing requirements rather than cleanly isolated state transitions.

## `sources/bpf-next/drivers/media/usb/gspca/m5602/m5602_ov7660.h`
- Purpose: OV7660 register/constants header and static sensor descriptor.
- Important symbols/config: register addresses (`COM8`, `MVFP`, `GAIN`, `PID`, `VER`), defaults for gain/color/exposure, descriptor with `i2c_slave_id = 0x42`, `i2c_regW = 1`.
- Dependencies/integration: consumed by `m5602_ov7660.c`; extends `m5602_sensor.h`.
- Risks: some defaults are declared but not surfaced as active controls in the backend, so the header documents more capability than the current control switch actually supports.
- Study notes: `COM8` and `MVFP` are the core control registers to track in the `.c` file.

## `sources/bpf-next/drivers/media/usb/gspca/m5602/m5602_ov9650.c`
- Purpose: OV9650 backend with multi-resolution Bayer modes, DMI-based orientation quirks, and auto/manual white balance, exposure, gain, and flip logic.
- Important symbols/config: `preinit_ov9650`, `init_ov9650`, `res_init_ov9650`; mode table provides QCIF/QVGA/CIF/VGA, using `.priv` as vertical offset; probe expects PID/VER `0x96/0x52`; `ov9650_flip_dmi_table` inverts default orientation for specific laptops.
- Dependencies/integration: uses bridge sync programming in `ov9650_start()` plus sensor register writes for resolution selection via `OV9650_COM7`.
- Risks: `ov9650_init()` also returns `0` even if writes failed; `ov9650_s_ctrl()` only dispatches master controls and HFLIP, not direct manual red/blue/gain/exposure/VFLIP IDs; `ov9650_set_hvflip()` restarts sync while streaming, which is correct for this hardware but makes flip state more invasive.
- Study notes: exposure is split across `AECHM`, `AECH`, and `COM1`; `priv` in the mode table is operational sync metadata, not opaque driver-private storage.

## `sources/bpf-next/drivers/media/usb/gspca/m5602/m5602_ov9650.h`
- Purpose: OV9650 register/bitfield header plus static sensor descriptor.
- Important symbols/config: format bits in `COM7`, auto bits in `COM8`, flip bits, `OV9650_LEFT_OFFSET`, defaults for gain/exposure/WB; descriptor uses `i2c_slave_id = 0x60`, `i2c_regW = 1`.
- Dependencies/integration: paired with `m5602_ov9650.c`; includes `linux/dmi.h` because runtime logic consults DMI tables.
- Risks: many `RSVD*` registers are named only by address, reflecting reverse-engineered rather than well-specified tuning.
- Study notes: the header gives the symbolic meaning for most of the init table literals, especially `COM7/COM8/COM2` behavior.

## `sources/bpf-next/drivers/media/usb/gspca/m5602/m5602_po1030.c`
- Purpose: PO1030 backend with Bayer output, sensor windowing/subsampling setup, and controls for WB, exposure, gain, and flip.
- Important symbols/config: `preinit_po1030`, `init_po1030`; probe checks `PO1030_DEVID_H == 0x30`; only `640x480` mode is exposed, though `po1030_start()` contains both `320` and `640` branches; custom green balance control is defined and registered.
- Dependencies/integration: driven entirely through `m5602_*` helpers; bridge sync is synthesized after sensor window registers are updated.
- Risks: latent 320x240 start logic is unreachable from the visible mode table; `po1030_s_ctrl()` does not directly handle manual red/green/blue balance, manual exposure, or VFLIP IDs; init comments acknowledge clock/FPS tradeoffs in low light, so timings are empirical.
- Study notes: this backend is relatively clear structurally because init loops switch explicitly over `BRIDGE` vs `SENSOR`.

## `sources/bpf-next/drivers/media/usb/gspca/m5602/m5602_po1030.h`
- Purpose: PO1030 register map, mode bits/defaults, and static sensor descriptor.
- Important symbols/config: frame/window geometry registers, gain/exposure registers, `AUTOCTRL*`, output-format control, flip bits, Bayer/raw flags, defaults for gain/exposure/color; descriptor uses `i2c_slave_id = 0xdc`, `i2c_regW = 1`.
- Dependencies/integration: shared by `m5602_po1030.c` and rooted in `m5602_sensor.h`.
- Risks: `PO1030_AUTO_SUBSAMPLING` and `PO1030_FRAME_EQUAL` are each defined twice with the same values, which is harmless but maintenance-noisy.
- Study notes: this header exposes more of the sensor geometry pipeline than the mode table currently uses.

## `sources/bpf-next/drivers/media/usb/gspca/m5602/m5602_s5k4aa.c`
- Purpose: S5K4AA backend with VGA/SXGA modes, page-mapped 2-byte register writes, and simple brightness/exposure/gain/noise/flip controls.
- Important symbols/config: `preinit_s5k4aa`, `init_s5k4aa`, `VGA_s5k4aa`, `SXGA_s5k4aa`; probe reads three 2-byte chunks and compares against `00 10 00 4b 33 75`; control set is brightness, exposure, gain, sharpness-as-noise-suppression, H/V flip.
- Dependencies/integration: uses `SENSOR_LONG` in command tables for 2-byte writes; selected by the m5602 core and started through mode-width-based script choice.
- Risks: no stop callback exists; flip handling depends on DMI-based inversion and direct bit/row/column-start adjustments, so orientation logic is hardware- and platform-specific; register dumps iterate every page and actively write test values.
- Study notes: most runtime setters first switch to page 2, so page selection is a prerequisite for understanding any control path.

## `sources/bpf-next/drivers/media/usb/gspca/m5602/m5602_s5k4aa.h`
- Purpose: S5K4AA page/register definitions, read-mode bits, defaults, and static sensor descriptor.
- Important symbols/config: page map constants, page-2 geometry/exposure/gain registers, row/column skip bits, flip bits, defaults for brightness/gain; descriptor uses `i2c_slave_id = 0x5a`, `i2c_regW = 2`.
- Dependencies/integration: paired with `m5602_s5k4aa.c`; includes `linux/dmi.h` because orientation quirks are host-specific.
- Risks: several symbols retain uncertain names/comments (`*_HI__`, `*_LO__`), showing that semantics are partly inferred from traces.
- Study notes: only a subset of touched sensor pages is formally documented here; other page accesses in the `.c` file remain literal.

## `sources/bpf-next/drivers/media/usb/gspca/m5602/m5602_s5k83a.c`
- Purpose: S5K83A backend with VGA Bayer streaming, LED control, and a rotation-detection kernel thread that dynamically flips the image.
- Important symbols/config: `preinit_s5k83a`, `init_s5k83a`, `start_s5k83a`; probe is weak and treats any non-`0xff` response from addresses `0x00/0x01` as success; `rotation_thread_function()` polls bridge GPIO every 100 ms.
- Dependencies/integration: uses `linux/kthread.h`, m5602 transport helpers, and V4L2 controls for brightness/exposure/gain/flip. `s5k83a_start()` creates a runtime thread and turns the LED on; `s5k83a_stop()` stops the thread and LED.
- Risks: detection heuristic can false-positive; rotation polling continues USB activity during streaming and ignores the return value from `s5k83a_get_rotation()` inside the thread; gain logic explicitly calls out undocumented register composition.
- Study notes: this is the only visible m5602 backend with concurrent runtime behavior, so it is the main place where sensor state changes outside direct V4L2 control callbacks.

## `sources/bpf-next/drivers/media/usb/gspca/m5602/m5602_s5k83a.h`
- Purpose: S5K83A constants header for flip/brightness/exposure/gain registers, GPIO masks, defaults, and static sensor descriptor.
- Important symbols/config: `S5K83A_FLIP`, `*_TUNE`, `S5K83A_PAGE_MAP`, `S5K83A_GPIO_LED_MASK`, `S5K83A_GPIO_ROTATION_MASK`; descriptor uses `i2c_slave_id = 0x5a`, `i2c_regW = 2`.
- Dependencies/integration: shared with `m5602_s5k83a.c`.
- Risks: the header covers only a small portion of the literal register space used in the backend, so many operational details still live as magic numbers in code.
- Study notes: the GPIO masks explain the bridge-side LED and rotation behavior used by the thread.

## `sources/bpf-next/drivers/media/usb/gspca/m5602/m5602_sensor.h`
- Purpose: common sensor abstraction layer for all m5602 sensor backends.
- Important symbols/config: private V4L2 control IDs for green balance and noise suppression; `enum sensors` matches the `force_sensor` module parameter values; `enum instruction` defines `BRIDGE`, `SENSOR`, `SENSOR_LONG`; `struct m5602_sensor` is the shared callback ABI.
- Dependencies/integration: includes `m5602_bridge.h`; every sensor header exports a static `struct m5602_sensor` instance conforming to this contract, and `m5602_core.c` uses it uniformly.
- Risks: no capability flags beyond `i2c_slave_id` and `i2c_regW`, so backend differences are encoded in ad hoc control logic and init tables.
- Study notes: understanding this struct is enough to see how sensor-specific files plug into the generic bridge/core flow.

## `sources/bpf-next/drivers/media/usb/gspca/mars.c`
- Purpose: gspca driver for Mars-Semi MR97311A JPEG webcams, including bridge init, MI sensor writes, JPEG header synthesis, and simple image/illuminator controls.
- Important symbols/config: `struct sd` stores cached JPEG header and control handles; `reg_w()` sends bulk writes; `mi_w()` programs the sensor; two JPEG modes are exposed (`320x240`, `640x480`); `mi_data` is the hardcoded sensor init table.
- Dependencies/integration: depends on gspca, `jpeg.h`, USB bulk transfers, and V4L2 control clustering. `sd_start()` creates the JPEG header, initializes bridge/sensor state, enables isochronous transfer, then applies current controls.
- Risks: packet framing is signature-based and can mis-sync if payload accidentally matches the marker pattern; the driver has almost no readback or validation; illuminator exclusivity is enforced by mutating sibling control state in `mars_s_ctrl()`.
- Study notes: `sd_pkt_scan()` prepends a synthetic JPEG header per frame, so the on-wire stream is not directly standard JPEG.

## `sources/bpf-next/drivers/media/usb/gspca/mr97310a.c`
- Purpose: gspca driver for MR97310A cameras covering multiple CIF/VGA products and several sensor families behind shared USB IDs.
- Important symbols/config: module param `force_sensor_type`; `struct sd` tracks camera type, sensor type, LCD-stop quirk, and exposure/clockdiv cluster; layered helpers `mr_write()`, `mr_read()`, `sensor_write_reg()`, `sensor_write1()`, `zero_the_pointer()`.
- Dependencies/integration: uses bulk USB I/O, gspca, and `pac_common.h` for SOF detection. `sd_config()` temporarily starts streaming to classify hardware from register `0x07`, then `sd_start()` performs a fresh clean start and selects CIF/VGA init paths.
- Risks: hardware classification is heuristic and product-ID dependent; some paths only “assume defaults” on unknown sensor responses; control availability and meaning change substantially by sensor family, so forced overrides can easily misprogram hardware.
- Study notes: the real structure is “classifier + per-sensor init/control branches”; read `start_cif_cam()` and `start_vga_cam()` separately rather than as one uniform camera path.

## `sources/bpf-next/drivers/media/usb/gspca/nw80x.c`
- Purpose: large multi-model gspca driver for NW800/NW801/NW802 bridges and many branded webcams, driven mostly by hardcoded register/I2C scripts.
- Important symbols/config: module param `webcam`; enums `bridges` and `webcams`; `webcam_chip[]` bridge mapping; `reg_w()`, `reg_r()`, `i2c_w()`, `reg_w_buf()` implement a mini command interpreter where each table entry is `reg_hi reg_lo len data...` and `I2C0` marks I2C transactions.
- Dependencies/integration: uses USB vendor control messages, gspca autogain helpers, and many device-specific byte arrays. `sd_config()` autodetects bridge type by probing writable registers and optional GPIO sensor IDs, then selects mode tables and script families.
- Risks: behavior is dominated by opaque scripts with mixed USB-register and I2C-register semantics; autodetection is heuristic; `i2c_w()` polls only a few times before `-ETIME`; wrong `webcam` override can mismatch the detected bridge; only some webcams support controls, and their gain/exposure register meanings differ per model.
- Study notes: start with `reg_w_buf()` and one specific webcam path. Most maintenance work is table discipline, not algorithmic logic.
