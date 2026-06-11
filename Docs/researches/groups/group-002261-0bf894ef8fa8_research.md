## `sources/bpf-next/drivers/media/usb/gspca/spca561.c`
- Purpose: GSPCA subdriver for Sunplus SPCA561 webcams, with separate logic for chip revisions `Rev012A` and `Rev072A`.
- Important symbols: `struct sd` stores revision, clustered controls, and autogain state; `sif_012a_mode` / `sif_072a_mode` describe per-revision pixel formats; the large `rev72a_*`, `spca561_161rev12A_*`, and `Pb100_*` tables are the effective hardware bring-up scripts.
- Dependencies/integration: built on `gspca.h`, V4L2 controls, USB vendor control messages, and optional `CONFIG_INPUT` shutter-button reporting; `sd_desc_12a` and `sd_desc_72a` register different init/start/control paths with the common gspca core.
- Risks: heavy use of magic register sequences, partial error handling in low-level USB/I2C helpers, revision-specific packet header sizes in `sd_pkt_scan`, and autogain implemented only for `Rev072A`.
- Study notes: `sd_config` actively verifies vendor/product IDs by reading device registers; `do_autogain` is the main adaptive algorithm, deriving luma from sensor averages and rewriting exposure/gain; `setwhite()` doubles as hue/contrast handling depending on revision.

## `sources/bpf-next/drivers/media/usb/gspca/sq905.c`
- Purpose: Bulk-streaming driver for SQ905 cameras that reads whole raw Bayer frames in a worker thread.
- Important symbols: `sq905_command()`, `sq905_read_data()`, and `sq905_ack_frame()` define the USB protocol; `sq905_mode[]` exposes 160x120, 320x240, and optional 640x480.
- Dependencies/integration: depends on `gspca.h`, `linux/workqueue.h`, and synchronous USB control/bulk calls; `sd_start()` launches `sq905_dostream()` on a single-thread workqueue and `sd_stop0()` tears it down.
- Risks: streaming depends on completing an entire frame before stopping to avoid desynchronization, the 64-byte frame header is assumed and discarded, and there are no controls to recover from poor image conditions.
- Study notes: `sd_init()` reads a 32-bit camera ID, uses bitmasks to infer high-resolution support and physical orientation, then configures `cam.input_flags` accordingly.

## `sources/bpf-next/drivers/media/usb/gspca/sq905c.c`
- Purpose: Variant bulk-streaming driver for SQ905C devices using a different command set and a header that carries frame length.
- Important symbols: `SQ905C_GET_ID`, `SQ905C_CAPTURE_*`, `sq905c_command()`, and `sq905c_dostream()`; `sq905c_mode[]` uses `V4L2_PIX_FMT_SQ905C` at 320x240 and 640x480.
- Dependencies/integration: same workqueue-driven pattern as `sq905.c`, but raw reads are direct `usb_bulk_msg()` calls after an initial control command; `sd_config()` probes firmware/version bytes to decide whether 640x480 is supported.
- Risks: the format depends on consumers understanding the proprietary SQ905C framing, `dev->cap_mode` is set in `sd_start()` but not visibly used afterward, and header-parsed size values fully drive read length.
- Study notes: unlike `sq905.c`, the 0x50-byte header is preserved as frame data; mode selection in `sd_start()` keys off `pixfmt.width`, not `curr_mode`.

## `sources/bpf-next/drivers/media/usb/gspca/sq930x.c`
- Purpose: Multi-sensor driver for SQ930x bridge chips, covering CCD and CMOS sensors through a mix of bridge “ucbus” writes and sensor I2C writes.
- Important symbols: `struct sd` carries exposure/gain controls, GPIO shadow state, detected sensor, and board type; `sensor_tb[]`, `capconfig[][]`, and the many `*_start_*` / `*_init_*` tables encode most device behavior.
- Dependencies/integration: integrates with gspca bulk streaming, V4L2 control clustering, and USB vendor control transfers; `sd_config()` seeds sensor/type from `id->driver_info`, `sd_init()` probes or refines that, and `sd_dq_callback()` applies deferred exposure changes.
- Risks: several sensors are explicitly unsupported (`OV7660`, `OV9630`), sensor detection relies on heuristic probing order, and timing-sensitive sleeps plus double-start sequences are part of normal startup.
- Study notes: `sd_isoc_init()` uses a single bulk URB sized to `width * height + 8`; `sd_pkt_scan()` treats each transfer as a full frame minus an 8-byte trailer; exposure programming differs sharply between CCD and CMOS paths in `setexposure()`.

## `sources/bpf-next/drivers/media/usb/gspca/stk014.c`
- Purpose: JPEG-oriented driver for the Syntek DV4000/STK014, reconstructing JPEG frames from a custom transport header.
- Important symbols: `reg_r()`, `reg_w()`, `rcv_val()`, and `snd_val()` implement the bridge register/bulk protocol; `set_par()` wraps parameter writes; `jpeg_hdr` stores a synthesized JPEG header.
- Dependencies/integration: depends on `gspca.h` and `jpeg.h`; `sd_start()` creates a JPEG header with `jpeg_define()` / `jpeg_set_qual()`, configures alternate USB interface settings, and starts streaming.
- Risks: extensive magic addresses and parameter words, a special-case sequence counter path for address `0x003f08`, and `sd_pkt_scan()` assumes a fixed 12-byte per-frame transport header.
- Study notes: frames start with `0xff 0xfe`, not a native JPEG SOI, so the driver injects its own header and appends `0xffd9` when a new frame begins; V4L2 controls map directly to opaque camera parameter IDs.

## `sources/bpf-next/drivers/media/usb/gspca/stk1135.c`
- Purpose: Raw Bayer driver for Syntek STK1135 hardware with dynamic frame sizing and MT9M112 sensor programming.
- Important symbols: `sensor_read()/sensor_write()` implement paged 16-bit sensor register access over the bridge serial bus; `stk1135_configure_mt9m112()` is the major sensor init script; `stk1135_pkt_header` is the packet ABI.
- Dependencies/integration: uses `stk1135.h` register definitions, gspca streaming callbacks, V4L2 H/V flip controls, and optional DQ callback logic to react to a physical flip sensor.
- Risks: only sensor ID `0x148c` is recognized meaningfully, but the driver still proceeds after logging “unknown”; packet sequencing and flip-state debounce are heuristic; startup is highly timing/PLL dependent.
- Study notes: `try_fmt()` exposes stepwise 32..1280 x 32..1024 even-sized raw Bayer frames; `sd_pkt_scan()` validates packet sequence numbers and interprets GPIO bit 8 as a laptop “rotated camera” switch.

## `sources/bpf-next/drivers/media/usb/gspca/stk1135.h`
- Purpose: Register map and packet-format header for the STK1135 driver.
- Important symbols: `STK1135_REG_*` constants cover GPIO, capture, serial bus, and timing-generator registers; `struct stk1135_pkt_header` defines the on-wire per-packet prefix; `STK1135_HDR_*` flag bits annotate frame starts and sequencing.
- Dependencies/integration: consumed directly by `stk1135.c` for register programming and packet parsing.
- Risks: this file is effectively ABI for both control traffic and stream decoding, so wrong constants or packing would break the driver silently.
- Study notes: the packet header is only 4 bytes, but `sd_pkt_scan()` in the C file treats frame-start packets as having a longer effective header.

## `sources/bpf-next/drivers/media/usb/gspca/stv0680.c`
- Purpose: Bulk-transfer driver for STV0680 cameras using a vendor-specific control protocol to negotiate mode and then receive one bulk frame at a time.
- Important symbols: `stv_sndctrl()` abstracts four request-type variants; `stv0680_get_video_mode()` / `stv0680_set_video_mode()` manage camera mode state; `struct sd` stores original/current/video modes and a runtime `v4l2_pix_format`.
- Dependencies/integration: plugs into gspca as a bulk device with one URB; `sd_config()` performs all meaningful probing and synthesizes a single advertised mode from hardware-reported bulk size and dimensions.
- Risks: probe depends on a long control-message handshake and exact descriptor contents, unexpected 16-byte packets cause frame discard, and userspace only sees one mode even if the device supports more.
- Study notes: the driver temporarily switches the camera into its preferred video mode during probe to discover transfer geometry, then restores the original mode and does the same on `stop0()`.

## `sources/bpf-next/drivers/media/usb/gspca/stv06xx/Kconfig`
- Purpose: Kconfig entry enabling the STV06XX gspca driver family.
- Important symbols/configuration: `CONFIG_USB_STV06XX` is a `tristate` depending on `USB_GSPCA`; module name is documented as `gspca_stv06xx`.
- Dependencies/integration: this is the build gate for the multi-file STV06XX bridge-plus-sensor module.
- Risks: none in logic; the main implication is packaging/build selection.
- Study notes: the STV06XX code is grouped under one module rather than separate per-sensor modules.

## `sources/bpf-next/drivers/media/usb/gspca/stv06xx/Makefile`
- Purpose: Build recipe for the STV06XX family driver.
- Important symbols/configuration: `gspca_stv06xx-objs` links `stv06xx.o` with `stv06xx_vv6410.o`, `stv06xx_hdcs.o`, `stv06xx_pb0100.o`, and `stv06xx_st6422.o`; `ccflags-y` adds the parent gspca include path.
- Dependencies/integration: confirms that sensor backends are compiled into one aggregate module.
- Risks: header-defined objects in this subtree rely on this specific single-module composition to avoid duplication issues.
- Study notes: the absence of separate compilation units for headers like `stv06xx_pb0100.h` is intentional.

## `sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx.c`
- Purpose: Core bridge driver for STV0600/602/610 and ST6422 hardware, delegating sensor-specific work to backend descriptors.
- Important symbols: `stv06xx_write_bridge()`, `stv06xx_read_bridge()`, and the generic sensor I2C helpers are the low-level transport layer; `stv06xx_config()` probes backends; `stv06xx_pkt_scan()` parses the chunked stream format.
- Dependencies/integration: depends on `stv06xx_sensor.h`, optional input support, and gspca isoc negotiation hooks; sensor backends provide `probe/init/start/stop/init_controls`.
- Risks: chunk parsing relies on many magic IDs, probe order determines which backend wins, and disconnect/cleanup split ownership of `sensor_priv`.
- Study notes: `stv06xx_isoc_init()` and `stv06xx_isoc_nego()` mutate endpoint max packet size to negotiate bandwidth; ST6422 is special-cased via `sd->to_skip` because its first lines are garbage.

## `sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx.h`
- Purpose: Shared bridge constants, `struct sd`, and helper declarations for the STV06XX module.
- Important symbols: bridge register addresses (`STV_I2C_*`, `STV_ISO_*`, `STV_LED_CTRL`, etc.), I2C buffer sizing constants, and bridge type enum `BRIDGE_STV600..BRIDGE_ST6422`.
- Dependencies/integration: included by the core and all sensor backends; `struct sd` is the common per-device state holding selected sensor, `sensor_priv`, skip state, and bridge type.
- Risks: `sensor_priv` is untyped and backend-specific, so lifecycle discipline matters; constants here define hardware ABI across the subtree.
- Study notes: this file also exposes the generic bridge/sensor read/write helper prototypes that backends reuse.

## `sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx_hdcs.c`
- Purpose: Sensor backend for HP HDCS-1000/1100 and HDCS-1020 devices.
- Important symbols: private `struct hdcs` stores array geometry, power state, and exposure timing constants; `hdcs_set_exposure()` converts user exposure into row/sub-row hardware timing; `hdcs_set_size()` computes centered sensor windows.
- Dependencies/integration: uses generic STV06XX bridge/sensor helpers and installs exposure/gain V4L2 controls through the backend callback table.
- Risks: exposure math is sensor-specific and timing-sensitive, comments note missing locking, and mode/window assumptions come from hardcoded geometry.
- Study notes: probe distinguishes 1x00 vs 1020 by sensor ID; `hdcs_init()` enables STV0600 emulation on STV602, runs bridge/sensor init tables, configures ADC timing, and sets full-array windowing.

## `sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx_hdcs.h`
- Purpose: HDCS register map, constants, init tables, and backend descriptors.
- Important symbols: `HDCS_*` register macros, `HDCS_REG_CONFIG(sd)` / `HDCS_REG_CONTROL(sd)` abstractions, `stv_bridge_init`, `stv_sensor_init`, and the `stv06xx_sensor_hdcs1x00` / `stv06xx_sensor_hdcs1020` descriptors.
- Dependencies/integration: consumed by `stv06xx_hdcs.c` and indirectly by the STV06XX core via exported backend objects.
- Risks: object definitions live in the header, so the build model must ensure single ownership; packet-size limits are fixed constants rather than runtime-derived.
- Study notes: the header encodes different default array sizes and timing assumptions for 1x00 vs 1020.

## `sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx_pb0100.c`
- Purpose: Sensor backend for the Photobit PB0100, with manual and automatic exposure/gain/white-balance controls.
- Important symbols: `struct pb0100_ctrls` stores clustered V4L2 controls; `pb0100_init_controls()` defines both standard controls and custom user controls for autogain target and “Natural Light Source”; `pb0100_start()` programs windowing and scan rate per mode/bandwidth.
- Dependencies/integration: uses STV06XX generic sensor helpers and installs backend-specific controls via `sensor_priv`.
- Risks: initialization is admitted to be unsorted and light on error handling, `sensor_priv` is used for controls rather than sensor state, and custom control IDs are ad hoc user-space extensions.
- Study notes: the driver supports 320x240 cropped mode and 352x288 full mode; autogain logic writes sensor thresholds rather than running a host-side feedback loop.

## `sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx_pb0100.h`
- Purpose: PB0100 register map, mode flags, function declarations, and backend descriptor.
- Important symbols: `PB_*` sensor register definitions, `PB0100_CROP_TO_VGA` / `PB0100_SUBSAMPLE` mode flags, and `stv06xx_sensor_pb0100` with packet-size bounds.
- Dependencies/integration: used by the PB0100 backend and the STV06XX core through the sensor descriptor.
- Risks: like other STV06XX sensor headers, it defines objects directly; packet size assumptions are hardcoded.
- Study notes: the header makes clear that PB0100 uses 16-bit I2C words (`i2c_len = 2`) unlike VV6410/HDCS.

## `sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx_sensor.h`
- Purpose: Common sensor-backend interface for the STV06XX bridge driver.
- Important symbols: `struct stv06xx_sensor` callback table, backend externs, and `IS_1020(sd)` helper macro.
- Dependencies/integration: this is the plug-in boundary between `stv06xx.c` and the sensor-specific implementations.
- Risks: the interface includes optional read/write callbacks that are not visibly central in the shown backends, so the abstraction is broader than the currently exercised paths.
- Study notes: per-mode `min_packet_size` / `max_packet_size` arrays are how backends participate in isoc bandwidth negotiation.

## `sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx_st6422.c`
- Purpose: Backend for the integrated ST6422 sensor/bridge variant, configured entirely through bridge registers rather than separate sensor I2C traffic.
- Important symbols: `st6422_mode[]` exposes 162x120 and 324x240-ish raw Bayer modes, with comments explaining hidden garbage lines; `st6422_init()` is a large bridge register script; control setters write bridge registers then commit via `0x143f`.
- Dependencies/integration: fits the same `stv06xx_sensor` backend interface used by external sensors, and relies on the core’s ST6422-specific frame-line skipping.
- Risks: comments acknowledge uncertainty about the hardware model, geometry intentionally mismatches the delivered lines, and `st6422_stop()` does not actually shut anything down.
- Study notes: `setgain()` writes RGB gains separately plus two “mystery” bridge registers, showing this backend is mostly reverse-engineered tuning.

## `sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx_st6422.h`
- Purpose: Declarations and sensor descriptor for the ST6422 backend.
- Important symbols: `stv06xx_sensor_st6422` sets fixed packet sizes and binds `probe/init/start/stop/init_controls`.
- Dependencies/integration: makes the integrated sensor look like another STV06XX backend to the core.
- Risks: the sensor abstraction is stretched here because this path does not use sensor I2C like the others.
- Study notes: min and max packet sizes are equal per mode, so there is effectively no bandwidth fallback path.

## `sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx_vv6410.c`
- Purpose: Backend for ST VV6410 sensors on STV06XX bridges.
- Important symbols: `vv6410_init()` writes a bridge init table plus raw sensor-init byte pairs; `vv6410_set_exposure()` maps a user exposure value into fine/coarse sensor registers; `vv6410_set_analog_gain()` writes low 4-bit analog gain.
- Dependencies/integration: uses STV06XX generic helpers and exposes exposure/gain controls; H/V flip code exists but the controls are intentionally disabled.
- Risks: only one mode is exposed, many writes ignore intermediate failures, and flip support is incomplete because image offsets would need renegotiation.
- Study notes: start/stop also drive the bridge LED; exposure uses a nonlinear transform before splitting into `VV6410_FINE*` and `VV6410_COARSE*`.

## `sources/bpf-next/drivers/media/usb/gspca/stv06xx/stv06xx_vv6410.h`
- Purpose: VV6410 register/bit definitions, static init data, and backend descriptor.
- Important symbols: `VV6410_*` register map, mode/control bit macros (`VV6410_HFLIP`, `VV6410_LOW_POWER_MODE`, etc.), `stv_bridge_init[]`, `vv6410_sensor_init[][]`, and `stv06xx_sensor_vv6410`.
- Dependencies/integration: supplies constants and startup data consumed by `stv06xx_vv6410.c`.
- Risks: object definitions in headers require the one-module build arrangement; packet sizes are fixed to 1023 bytes.
- Study notes: `VV6410_CIF_LINELENGTH` is the constant used in exposure conversion, so sensor timing is partly encoded here rather than in the C file.

## `sources/bpf-next/drivers/media/usb/gspca/sunplus.c`
- Purpose: Shared JPEG driver for several Sunplus/SPCA5xx bridges (`SPCA504`, `504B`, `504C`, `533`, `536`) and many branded variants.
- Important symbols: `struct sd` tracks bridge/subtype, autogain flag, and JPEG header; `spca504_*`, `spca504A_*`, `spca504B_*`, and `spca50x_*` helpers implement bridge-specific command/acknowledgement flows; qtables are embedded as static arrays.
- Dependencies/integration: depends on `gspca.h`, `jpeg.h`, and bridge-specific USB vendor commands; `sd_config()` selects mode tables by bridge and subtype, while `sd_start()` creates a JPEG header and drives the right start sequence.
- Risks: dense subtype branching, many magic register writes, partial USB error propagation, and `sd_pkt_scan()` mutates incoming packet data to escape `0xff` bytes before framing JPEG.
- Study notes: autogain is only a stored control until start time on some hardware, not a host feedback algorithm; the packet parser has bridge-specific SOF offsets and treats raw frame payload as JPEG-without-escaping.

## `sources/bpf-next/drivers/media/usb/gspca/t613.c`
- Purpose: JPEG-compliant driver for T613-based webcams with several sensor variants and a large user-control surface.
- Important symbols: `sensor_data[]` holds per-sensor init/tuning scripts; `gamma_table` and `effects_table` implement host-selected image transforms; `setawb_n_RGB()` manages clustered AWB/manual RGB gain state.
- Dependencies/integration: uses `gspca.h`, optional `CONFIG_INPUT` button reporting, and direct USB vendor writes for both bridge and sensor programming; `sd_init()` detects the sensor from register reads and applies variant-specific setup.
- Risks: many writes ignore transport errors, OM6802 reset/poll loops are timing-sensitive, control availability differs by sensor, and much behavior is encoded as opaque register tables.
- Study notes: `sd_g_volatile_ctrl()` reads live gains back from hardware when AWB is enabled; `sd_pkt_scan()` strips a 2-byte prefix and treats payload as already-JPEG, using control packets starting with `0x5a` to report the shutter button.
