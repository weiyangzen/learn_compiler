## `sources/bpf-next/drivers/media/usb/gspca/dtcs033.c`
- Purpose: GSPCA subdriver for Scopium DTCS033 astro camera (`0547:7303`), exposing two 640x480 raw Bayer-related modes over bulk USB.
- Important symbols: `reg_rw` / `reg_reqs` issue vendor control messages; `dtcs033_start_reqs` / `dtcs033_stop_reqs` are hard-coded device init/shutdown scripts; `dtcs033_pkt_scan` accepts only full `640*512` transfers and strips 16 lines at top/bottom; `dtcs033_setexposure` maps V4L2 exposure/gain to device register values.
- Dependencies/integration: Built on `gspca_dev`, `gspca_frame_add`, V4L2 controls, and USB control messaging; registered via `sd_desc` and `gspca_dev_probe`.
- Risks: Heavy reliance on opaque magic USB sequences; `reg_rw` always uses `usb_rcvctrlpipe` even for OUT requests, so behavior depends on host stack tolerance; packet scanner discards any non-full bulk frame; exposure/gain mappings are device-specific and undocumented.
- Study notes: Mode table advertises `GREY` and `SRGGB8`, but comments imply raw Bayer vs demosaiced handling; clustered `EXPOSURE`+`GAIN` controls are updated only while streaming.

## `sources/bpf-next/drivers/media/usb/gspca/etoms.c`
- Purpose: GSPCA driver for Etoms ET61x151 webcams with two sensor families: `PAS106` and `TAS5130CXX`.
- Important symbols: `reg_r`, `reg_w_val`, `reg_w` access bridge registers; `i2c_w` / `i2c_r` proxy sensor register access; `Et_init1` and `Et_init2` are separate sensor init flows; `do_autogain` computes luma from `ET_LUMA_CENTER` and adjusts PAS106 gain.
- Dependencies/integration: Uses GSPCA control hooks, `dq_callback` for periodic autogain, V4L2 controls for brightness/contrast/saturation/autogain, and sensor choice from `usb_device_id.driver_info`.
- Risks: USB helpers ignore return codes and do not funnel errors through `usb_err`; many undocumented register writes; autogain only really works for PAS106; packet parsing trusts header layout and uses `data[0..5]` without guarding very short packets.
- Study notes: Resolution tables differ by sensor; `cam_mode[].priv` doubles as low/high-resolution selector for compression/pixel-clock programming.

## `sources/bpf-next/drivers/media/usb/gspca/finepix.c`
- Purpose: Fujifilm FinePix webcam-mode subdriver that retrieves JPEG frames over bulk transfers using a worker thread.
- Important symbols: `command()` sends 12-byte reset/frame-request control payloads; `dostream()` loops requesting a frame then reading `0x2000` chunks until short read or JPEG EOI (`0xffd9`); `NEXT_FRAME_DELAY` is critical to avoid stale frames/disconnects.
- Dependencies/integration: Uses GSPCA bulk mode with `bulk_nurbs == 0`, meaning the subdriver drives synchronous bulk reads itself from a workqueue; `sd_stop0` flushes that worker.
- Risks: Timing-sensitive protocol; timeout paths restart the loop rather than surfacing detailed errors; no controls; assumes `urb[0]` and its pipe are already provisioned by core.
- Study notes: `fpix_mode` is fixed to JPEG 320x240; startup sequence resets device, drains one bulk response, requests one frame, clears halt, then schedules the worker.

## `sources/bpf-next/drivers/media/usb/gspca/gl860/Kconfig`
- Purpose: Kconfig entry for the GL860 family driver.
- Important symbols/configuration: `config USB_GL860`, `tristate`, depends on `VIDEO_DEV && USB_GSPCA`, module name `gspca_gl860`.
- Dependencies/integration: Enables building the multi-file GL860 bridge/sensor driver set.
- Risks: None in logic; only build-time gating.
- Study notes: This is the user-facing enable switch for all `gl860*.c` objects.

## `sources/bpf-next/drivers/media/usb/gspca/gl860/Makefile`
- Purpose: Build recipe for the GL860 driver module.
- Important symbols/configuration: Produces `gspca_gl860.o` from `gl860.o` plus sensor-specific translation units `gl860-mi1320.o`, `gl860-ov2640.o`, `gl860-ov9655.o`, `gl860-mi2020.o`; adds `-I$(srctree)/drivers/media/usb/gspca`.
- Dependencies/integration: Couples the bridge core with all supported sensors into one module.
- Risks: Sensor support is statically linked into one object, so symbol/interface mismatches across files matter.
- Study notes: The include path shows these files depend on shared GSPCA headers outside the subdirectory.

## `sources/bpf-next/drivers/media/usb/gspca/gl860/gl860-mi1320.c`
- Purpose: MI1320 sensor backend for the GL860 bridge, mostly as scripted register programming tables plus control application logic.
- Important symbols: `mi1320_init_settings` seeds per-control defaults/maxima and binds sensor callbacks into `struct sd`; `common()` pushes shared bridge/sensor setup; `mi1320_sensor_settings()` selects 640/800/1280 scripts; `mi1320_camera_settings()` maps V4L2-like cached values to `ctrl_out` transactions.
- Dependencies/integration: Requires `gl860.h` types/macros, especially `struct sd`, `fetch_validx`, `keep_on_fetching_validx`, and GL860 control transport aliases.
- Risks: Almost entirely magic tables with minimal semantic labeling; duplicated hue programming block; some controls are intentionally marked broken (`contrast vmax = 0` comment mismatch); resolution logic depends on `.priv` enums from the bridge core.
- Study notes: `mirrorMask` is combined with user mirror/flip to compensate physical rotation detected elsewhere in `gl860.c`.

## `sources/bpf-next/drivers/media/usb/gspca/gl860/gl860-mi2020.c`
- Purpose: MI2020 sensor backend for GL860, with a large amount of sequenced register/index-data scripting and delayed control application.
- Important symbols: `mi2020_init_settings` defines defaults/ranges; `common()` performs bridge-wide initialization; `mi2020_init_post_alt()` is the major resolution- and mode-dependent bring-up path; `mi2020_camera_settings()` updates AC frequency, white balance preset, hvflip, brightness, contrast/gamma, backlight, sharpness, and hue/swapRB.
- Dependencies/integration: Uses `fetch_validx`, `fetch_idxdata`, `ctrl_in/out`, and state fields in `struct sd` like `nbIm`, `waitSet`, `mirrorMask`, `swapRB`.
- Risks: Extremely stateful and timing-heavy with many `msleep()` calls; controls are deferred until at least 4 images have arrived; many hardware behaviors are encoded as opaque 3-byte writes and tables; white balance/saturation comments note some controls are not true hardware support.
- Study notes: `nbIm` is a warm-up counter; hvflip handling is multi-phase and resolution-specific, indicating sensor orientation changes are expensive.

## `sources/bpf-next/drivers/media/usb/gspca/gl860/gl860-ov2640.c`
- Purpose: OV2640 sensor backend for GL860, again table-driven but with more direct per-control register writes.
- Important symbols: `ov2640_init_settings` populates ranges/defaults; `common()` issues the shared sensor programming table; `ov2640_init_post_alt()` performs mode-specific setup for 640/800/1280/1600; `ov2640_camera_settings()` applies backlight, brightness, white balance, contrast, saturation, sharpness, hue, gamma, mirror, and flip.
- Dependencies/integration: Relies on `gl860.c` for stream lifecycle and rotation handling, and on `gl860.h` macros like `_OV2640_`.
- Risks: Backlight is written twice intentionally because the first write is not considered persistent; mode scripts are fragile and heavily magic-numbered; mirror/flip path expects specific readback values (`c28`, `ca8`, `c50`) but does not branch on mismatches.
- Study notes: Hue values `>=255` are repurposed as channel swap (`swapRB`), not as a normal hue continuum.

## `sources/bpf-next/drivers/media/usb/gspca/gl860/gl860-ov9655.c`
- Purpose: OV9655 sensor backend for GL860, with simpler exposed controls than other GL860 sensors.
- Important symbols: `ov9655_init_settings` only exposes brightness and hue-derived channel swap; `ov9655_init_post_alt()` downloads either `tbl_640` or `tbl_1280`, then runs a long post-init handshake using repeated `ctrl_in`/`keep_on_fetching_validx`; `ov9655_camera_settings()` only pushes brightness and `swapRB`.
- Dependencies/integration: Uses the same GL860 helper API and lifecycle callback slots as other sensors.
- Risks: Post-alt sequence depends on repeated polling of register `0x801e` returning `0x04`; controls are intentionally sparse; no mirror/flip/autofrequency support here.
- Study notes: This backend demonstrates the pattern used by GL860: cached software state in `struct sd`, sensor-specific callback binding, and resolution encoded in mode `.priv`.

## `sources/bpf-next/drivers/media/usb/gspca/gl860/gl860.c`
- Purpose: Core GL860 bridge driver that detects sensor type, selects sensor backend, handles generic controls, packet parsing, and orientation-based mirror compensation.
- Important symbols: `sd_config` chooses sensor and mode table, possibly via module param `sensor`; `gl860_guess_sensor` probes bridge/sensor registers to differentiate MI1320/MI2020/OV2640/OV9655; `gl860_RTx` is the generic USB control transport; `sd_pkt_scan` splits frames on `0x0202` marker and optionally skips leading data for `swapRB`; `sd_callback` polls orientation and applies delayed settings.
- Dependencies/integration: Depends on `gl860.h` declarations and sensor init functions; integrates with GSPCA via `sd_desc_*` tables and `gspca_dev_probe`.
- Risks: Uses a global static function pointer `dev_init_settings`, so sensor init dispatch is process-global rather than per-device; sensor detection is heuristic and timing-sensitive; packet scanner casts packet start to `s16` without explicit alignment handling; many sensor-specific side effects are triggered from `dq_callback`.
- Study notes: Module params `AC50Hz` and `sensor` override runtime defaults; `sd_s_ctrl` only caches values and marks `waitSet`, actual hardware writes happen in sensor backends during callbacks.

## `sources/bpf-next/drivers/media/usb/gspca/gl860/gl860.h`
- Purpose: Shared declarations for the GL860 bridge core and sensor backends.
- Important symbols: sensor IDs and convenience macros (`_MI1320_`, `_OV2640_`, etc.), resolution enums (`IMAGE_640`..`IMAGE_1600`), `struct sd_gl860` for cached controls, `struct sd` for per-device state and backend callbacks, `struct validx` / `struct idxdata` for scripted register tables.
- Dependencies/integration: Bridges all GL860 translation units and imports `gspca.h`.
- Risks: Sensor macros depend on a local variable named `gspca_dev`, which is concise but fragile; callback fields are mandatory for correct backend selection but not type-checked beyond signatures.
- Study notes: The header encodes the GL860 architecture: one bridge core plus sensor-specific callback implementations.

## `sources/bpf-next/drivers/media/usb/gspca/gspca.c`
- Purpose: Main GSPCA framework: device probe/registration, V4L2 ioctl plumbing, vb2 queueing, USB URB lifecycle, frame assembly, input button support, and PM suspend/resume.
- Important symbols: `gspca_dev_probe{,2}` allocate/register a `gspca_dev` and invoke subdriver hooks; `gspca_init_transfer` negotiates endpoints/altsettings, creates URBs, calls subdriver `start`, and submits transfers; `gspca_frame_add` is the core frame builder around `FIRST/INTER/LAST/DISCARD_PACKET`; `fill_frame`, `isoc_irq`, `bulk_irq` dispatch packets to subdriver `pkt_scan`; `gspca_stream_off` handles orderly stop.
- Dependencies/integration: All subdrivers in this subset depend on the `sd_desc` contract and exported symbols like `gspca_dev_probe`, `gspca_disconnect`, `gspca_frame_add`, `gspca_suspend`, `gspca_resume`.
- Risks: Complex concurrency around `usb_lock`, queue state, URB callbacks, and worker-based subdrivers; some subdrivers bypass normal URB flow (`bulk_nurbs == 0`, `no_urb_create`), so framework assumptions vary; endpoint bandwidth selection is heuristic.
- Study notes: The ABI surface for subdrivers is effectively `struct sd_desc` plus `struct gspca_dev`; this file is the place to understand streaming state transitions and control setup order.

## `sources/bpf-next/drivers/media/usb/gspca/gspca.h`
- Purpose: Public internal header for GSPCA subdrivers.
- Important symbols: debug levels, `struct cam` mode/transfer description, `struct sd_desc` callback table, packet type enum, `struct gspca_dev` shared per-device state, and exported framework APIs.
- Dependencies/integration: Included by every subdriver here; couples them to V4L2, videobuf2, USB, and optional input support.
- Risks: `struct sd_desc` has many optional callbacks, so missing initialization changes framework behavior materially; `gspca_dev` is large and shared across core/subdrivers, making field ownership important.
- Study notes: For research, this header defines the subdriver contract more clearly than any single subdriver source.

## `sources/bpf-next/drivers/media/usb/gspca/jeilinj.c`
- Purpose: Driver for Jeilin dual-mode bulk/JPEG cameras, with a richer SPORTSCAM_DV15 variant exposing runtime controls.
- Important symbols: `jlj_write2` / `jlj_read1` send 2-byte commands and read 1-byte responses; `jlj_start` runs a scripted command list, optionally truncated for DV15; `sd_pkt_scan` recognizes frame start via `FRAME_START`, prepends a synthetic JPEG header, and counts remaining fixed-size blocks; control setters program frequency, camera quality, autogain, and RGB balance.
- Dependencies/integration: Uses GSPCA bulk transfer with JPEG helper functions from `jpeg.h`; exposes V4L2 JPEG compression quality via `get_jcomp` / `set_jcomp`.
- Risks: Assumes fixed `0x200` packet size and fixed frame header layout; stop logic drains remaining bulk blocks by scanning for JPEG EOI; many commands are opaque and device-type dependent.
- Study notes: JPEG quality control maps userspace quality to a reversed device “cam quality” scale and also regenerates the software JPEG header quantization tables.

## `sources/bpf-next/drivers/media/usb/gspca/jl2005bcd.c`
- Purpose: JL2005B/C/D webcam driver using a worker thread to synchronously fetch framed bulk data.
- Important symbols: `jl2005c_get_firmware_id` reads six registers to classify CIF vs VGA style devices; `jl2005c_stream_start_*` selects one of four resolution-specific startup scripts; `jl2005c_dostream` starts each frame with `jl2005c_start_new_frame`, reads the header block, then pulls remaining bytes until frame complete.
- Dependencies/integration: Uses GSPCA bulk mode plus a scheduled workqueue rather than asynchronous URB streaming; `sd_stop0` flushes the worker while respecting `usb_lock`.
- Risks: Frame acquisition allocates a temporary 0x200 buffer per worker run; header-based framing trusts `buffer[0x07] * block_size`; no runtime controls; many hardcoded delays.
- Study notes: The file is described as a “library” but is a full driver translation unit with probe/start/stop hooks.

## `sources/bpf-next/drivers/media/usb/gspca/jpeg.h`
- Purpose: Shared JPEG header synthesis utility for GSPCA subdrivers that receive JPEG entropy data without full headers.
- Important symbols: `jpeg_head` is a canned SOI/DQT/DHT/SOF0/SOS template; `JPEG_QT0_OFFSET`, `JPEG_QT1_OFFSET`, `JPEG_HEIGHT_OFFSET`, `JPEG_HDR_SZ` expose patch points; `jpeg_define` fills width/height/sampling; `jpeg_set_qual` rescales quantization tables from a quality value.
- Dependencies/integration: Included directly by JPEG-producing drivers like `jeilinj.c`.
- Risks: Header generation is static and assumes baseline JPEG; quality scaling is simple and not device-aware; `CONEX_CAM` toggles header length/layout at compile time.
- Study notes: This is binary-format relevant: it directly constructs userspace-visible JPEG bitstreams.

## `sources/bpf-next/drivers/media/usb/gspca/kinect.c`
- Purpose: GSPCA driver for Kinect camera endpoints, supporting either RGB/IR video or depth mode based on module parameter `depth_mode`.
- Important symbols: `send_cmd` builds/parses Kinect control packets with `cam_hdr`; `write_register` wraps register write commands; `sd_start_video` and `sd_start_depth` program format/resolution/FPS registers and enable the selected stream; `sd_pkt_scan` uses stream-specific flags to delineate `FIRST/INTER/LAST` packets.
- Dependencies/integration: Integrates as a normal GSPCA subdriver with different `sd_desc`/mode tables for video vs depth; uses direct USB vendor control transfers instead of `gspca_dev->usb_buf`.
- Risks: Very protocol-specific; many writes ignore failure returns in startup paths; packet scanner trusts a 12-byte header and only logs unknown flags; mode choice is global module state, not per-device.
- Study notes: Mode `.priv` bitmasks encode resolution, pixel format, and FPS hints compactly.

## `sources/bpf-next/drivers/media/usb/gspca/konica.c`
- Purpose: Driver for Konica-chipset cameras such as Intel YC76, notable for using two isochronous endpoints in parallel.
- Important symbols: `sd_start` manually creates four URBs because `cam.no_urb_create = 1`; `sd_isoc_irq` pairs a status URB and data URB by `start_frame`, using status bytes to detect frame starts, padding drops, and snapshot button state; register helpers `reg_w` / `reg_r` talk to vendor requests `0x02`/`0x03`.
- Dependencies/integration: Uses GSPCA only for high-level device lifecycle and control registration; low-level URB creation/submission is custom because the core assumes one transfer endpoint.
- Risks: Synchronization between status and data URBs depends on matching `start_frame`; packet data sizes and status packet lengths are assumed; control changes stop and restart streaming around every register write.
- Study notes: Input-button support is implemented through `other_input = 1` and status-bit polling inside the isoc IRQ path.

## `sources/bpf-next/drivers/media/usb/gspca/m5602/Kconfig`
- Purpose: Kconfig entry for the ALi m5602 driver family.
- Important symbols/configuration: `config USB_M5602`, `tristate`, depends on `VIDEO_DEV && USB_GSPCA`, module name `gspca_m5602`.
- Dependencies/integration: Enables the bridge plus multiple sensor backends named in the Makefile.
- Risks: None in logic.
- Study notes: This mirrors the GL860 build structure: one bridge driver with multiple sensor companions.

## `sources/bpf-next/drivers/media/usb/gspca/m5602/Makefile`
- Purpose: Build recipe for the m5602 driver module.
- Important symbols/configuration: Produces `gspca_m5602.o` from `m5602_core.o` plus sensor-specific objects `m5602_ov9650.o`, `m5602_ov7660.o`, `m5602_mt9m111.o`, `m5602_po1030.o`, `m5602_s5k83a.o`, `m5602_s5k4aa.o`; adds the common GSPCA include path.
- Dependencies/integration: Establishes the m5602 bridge/sensor composition at link time.
- Risks: Shared bridge/sensor ABI is spread across multiple TUs, so header stability matters.
- Study notes: Only the bridge header is visible in this prompt, not the implementation files.

## `sources/bpf-next/drivers/media/usb/gspca/m5602/m5602_bridge.h`
- Purpose: Shared bridge-register map and per-device state for the ALi m5602 driver family.
- Important symbols: A large set of bridge register defines (`M5602_XB_*`, `M5602_OB_*`), endpoint addresses, timeout constants, and `struct sd` carrying sensor pointer, frame tracking, rotation thread, and multiple V4L2 control clusters (AWB, exposure, gain, flip).
- Dependencies/integration: Includes `gspca.h` and forward-declares bridge/sensor I/O helpers `m5602_read_bridge`, `m5602_write_bridge`, `m5602_write_sensor`, `m5602_read_sensor`; intended for bridge core plus sensor backends.
- Risks: The visible header references `struct m5602_sensor` but that type definition is not in this prompt; many register names are raw numeric aliases with limited semantic grouping beyond comments.
- Study notes: Compared with GL860, this header suggests a more formalized sensor abstraction and explicit control clustering in the per-device state.
