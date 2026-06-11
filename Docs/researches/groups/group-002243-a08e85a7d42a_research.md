## `sources/bpf-next/drivers/media/usb/airspy/airspy.c`
- Purpose: full USB/V4L2 SDR driver for AirSpy. It exposes one SDR capture node, manages control transfers for tuning/gain, and streams bulk USB samples into `vb2` buffers.
- Important symbols: `struct airspy` is the central device state; `airspy_ctrl_msg()` is the firmware command gateway; `airspy_urb_complete()` handles bulk sample ingestion; `airspy_vb2_ops`, `airspy_ioctl_ops`, and `airspy_ctrl_ops` bind the device into V4L2/videobuf2/control frameworks. Supported sample format is only `V4L2_SDR_FMT_RU12LE`, backed by `BULK_BUFFER_SIZE`.
- Dependencies/integration: depends on USB core, V4L2 SDR APIs, vb2, and control/event helpers. Probe registers a `v4l2_device`, control handler, queue, and `video_device`; disconnect unregisters them and drops the USB handle.
- Risks: `airspy_ctrl_msg()` only whitelists a narrow command subset, so new firmware commands require explicit switch updates. Streaming is built around fixed-size coherent buffers and a single pixel format, so format/rate extensibility is limited. Control commands for gain/AGC are encoded through USB control direction/value/index conventions that are easy to break if modified without protocol docs.
- Study notes: the lock ordering comment matters: `v4l2_lock` before `vb_queue_lock`. Stream lifetime is `start_streaming()` -> alloc coherent buffers -> alloc/submit URBs -> `CMD_RECEIVER_MODE=1`; stop tears this down in reverse and marks queued buffers error.

## `sources/bpf-next/drivers/media/usb/as102/Kconfig`
- Purpose: build-time option for the Abilis AS102 USB DVB receiver driver.
- Important configuration: `CONFIG_DVB_AS102` is tristate, depends on `DVB_CORE && USB && I2C && INPUT`, and selects `FW_LOADER`.
- Integration role: enables compilation of the `dvb-as102` composite object and ensures firmware-loading infrastructure is available.
- Risks/study notes: no sub-options here; runtime behavior is instead driven by module parameters in `as102_drv.c`.

## `sources/bpf-next/drivers/media/usb/as102/Makefile`
- Purpose: assembles the AS102 driver objects into `dvb-as102.o`.
- Important symbols/config: object list includes driver core, firmware upload, command transport, stream commands, USB transport, and config commands. `ccflags-y` adds the DVB frontend include path.
- Integration role: ties the USB glue, command protocol layer, and firmware support into one module behind `CONFIG_DVB_AS102`.
- Risks/study notes: the module has a split architecture; missing one object would remove protocol functionality rather than fail obviously at compile-time elsewhere.

## `sources/bpf-next/drivers/media/usb/as102/as102_drv.c`
- Purpose: top-level AS102 DVB driver logic. It owns module parameters, DVB demux/feed handling, frontend callback glue, stream start/stop policy, and adapter registration.
- Important symbols: module params `dual_tuner`, `fw_upload`, `pid_filtering`, `ts_auto_disable`, `elna_enable`; feed handlers `as102_dvb_dmx_start_feed()` / `as102_dvb_dmx_stop_feed()`; frontend ops bridge `as102_fe_ops`; adapter lifecycle `as102_dvb_register()` / `as102_dvb_unregister()`.
- Dependencies/integration: depends on the USB-layer `as102_usb_driver`, command helpers from `as10x_cmd*`, firmware upload, and a frontend attach routine from `as102_fe.h`. It registers the DVB adapter/demux/frontend and optionally uploads firmware after registration.
- Risks: PID filtering is optional and capped to 16 hardware filters when enabled; otherwise software demux handles up to 256 feeds. Streaming reference counting uses `streaming++/--` under `sem`; incorrect future callers could desynchronize hardware stream state. `try_then_request_module(as102_fw_upload(...), "firmware_class")` is unusual and worth checking if debugging FW load timing.
- Study notes: `ts_auto_disable` changes semantics materially by sending explicit firmware start/stop stream commands around USB URB start/stop; without it, transport state is mostly bus-op driven.

## `sources/bpf-next/drivers/media/usb/as102/as102_drv.h`
- Purpose: shared driver-private declarations for AS102 core and USB transport.
- Important symbols: `struct as10x_bus_adapter_t` wraps USB device, transport token storage, command buffers, sequence ID, and bus-private ops; `struct as102_dev_t` adds DVB adapter/frontend/demux state plus USB stream resources.
- Dependencies/integration: includes command, handle, and USB-driver headers; this is the structural contract shared across `as102_drv.c`, firmware code, command helpers, and USB glue.
- Risks/study notes: `stream` plus `stream_urb[MAX_STREAM_URB]` are owned by the USB layer, while DVB fields are owned by the driver layer; that split is important when tracing lifetime issues.

## `sources/bpf-next/drivers/media/usb/as102/as102_fw.c`
- Purpose: firmware-loader implementation for AS102 devices using Intel HEX firmware blobs split into two staged files.
- Important symbols: firmware filenames (`as102_st_fw1/2`, `as102_dt_fw1/2`), `parse_hex_line()` for Intel HEX decoding, `as102_firmware_upload()` for packetization, and `as102_fw_upload()` as the public entry point.
- Dependencies/integration: uses `request_firmware()`, device-specific upload callback `bus_adap->ops->upload_fw_pkt`, and `dual_tuner` to choose firmware variants. Called from `as102_dvb_register()`.
- Risks: `parse_hex_line()` assumes newline-terminated HEX lines and minimal validation beyond leading `:`; malformed firmware could fail late. The `cmd` argument in `as102_firmware_upload()` is unused in visible code, suggesting historical API drift. Upload protocol is packet-size sensitive (`MAX_FW_PKT_SIZE`), so format changes would ripple across parser and transport.
- Study notes: EOF is encoded as a 2-byte request `{0x00, 0x03}`; normal data records use `{0x00, 0x01}` plus address and payload. There is an intentional `mdelay(100)` between part 1 and part 2.

## `sources/bpf-next/drivers/media/usb/as102/as102_fw.h`
- Purpose: firmware packet format definitions and firmware uploader declaration.
- Important symbols: `MAX_FW_PKT_SIZE`, `struct as10x_raw_fw_pkt`, and `struct as10x_fw_pkt_t`, both `__packed` to match wire layout.
- Dependencies/integration: shared by firmware upload code and USB packet transport. Exposes `as102_fw_upload()` to kernel-side callers.
- Risks/study notes: packed layout is ABI-relevant; changing it breaks firmware download framing immediately.

## `sources/bpf-next/drivers/media/usb/as102/as102_usb_drv.c`
- Purpose: USB transport implementation for AS102. It probes USB IDs, allocates coherent stream buffers/URBs, performs control/bulk transfers, exposes a minor device, and bridges into DVB registration.
- Important symbols: `as102_usb_driver`, `as102_priv_ops`, `as102_usb_xfer_cmd()`, `as102_send_ep1()`, `as102_read_ep2()`, `as102_alloc_usb_stream_buffer()`, and `as102_urb_stream_irq()`.
- Dependencies/integration: exports `as102_usb_driver` used by `module_usb_driver(as102_usb_driver)` in `as102_drv.c`; provides the concrete bus ops consumed by command and firmware layers.
- Risks: stream URBs resubmit themselves while `streaming` is nonzero, so counter integrity is critical. Probe error handling is split across `failed`, `failed_stream`, and `failed_dvb`; resource ownership is subtle. The class driver/minor interface seems mostly for lifetime management, not richer userspace I/O.
- Study notes: transport uses USB control endpoint for commands and bulk endpoint 2 for TS data. `as102_device_names` and `as102_elna_cfg` must stay aligned with `as102_usb_id_table`.

## `sources/bpf-next/drivers/media/usb/as102/as102_usb_drv.h`
- Purpose: AS102 USB-specific constants and token layout.
- Important symbols: USB vendor request IDs `AS102_USB_DEVICE_TX_CTRL_CMD` / `RX_CTRL_CMD`, supported VID/PID/name constants, `as102_urb_stream_irq()` prototype, and `struct as10x_usb_token_cmd_t`.
- Dependencies/integration: included by core driver headers and USB implementation; supplies the device-ID metadata used in probe.
- Risks/study notes: the comment explicitly says the device-name table must match the USB ID table cardinality; probe checks this at runtime.

## `sources/bpf-next/drivers/media/usb/as102/as10x_cmd.c`
- Purpose: command-construction and response-parsing layer for common AS10x control operations.
- Important symbols: command helpers `as10x_cmd_turn_on/off`, `set_tune`, `get_tune_status`, `get_tps`, `get_demod_stats`, `get_impulse_resp`; framing helpers `as10x_cmd_build()` and `as10x_rsp_parse()`.
- Dependencies/integration: all helpers operate on `struct as10x_bus_adapter_t` command/response buffers and call the bus `xfer_cmd` op supplied by the USB layer.
- Risks: all commands mutate a shared `cmd_xid`; correct external locking around adapter access matters. Wire-format conversion is manual and uses explicit endian conversions throughout; missing one would create silent protocol corruption.
- Study notes: this file is the main source for request/response lengths and procedure IDs used over the control transport.

## `sources/bpf-next/drivers/media/usb/as102/as10x_cmd.h`
- Purpose: full AS10x wire-protocol schema for control requests/responses.
- Important symbols: `enum control_proc`, request/response unions for each command, packed `struct as10x_cmd_header_t`, packed `struct as10x_cmd_t`, and public helper prototypes.
- Dependencies/integration: consumed by every command helper, USB token definitions, and any frontend/driver logic that needs transport structs.
- Risks: this is ABI-critical packed layout. The protocol multiplexes many command bodies through one `union`, so request length correctness from callers is essential.
- Study notes: `HEADER_SIZE` and `SERVICE_PROG_ID/VERSION` are core protocol constants; context commands are special-cased and do not follow the common response format.

## `sources/bpf-next/drivers/media/usb/as102/as10x_cmd_cfg.c`
- Purpose: AS10x configuration/context command helpers.
- Important symbols: `as10x_cmd_get_context()`, `as10x_cmd_set_context()`, `as10x_cmd_eLNA_change_mode()`, and `as10x_context_rsp_parse()`.
- Dependencies/integration: sits on top of the generic command transport, using the context request/response layout from `as10x_cmd.h`.
- Risks: context responses are parsed differently from common commands; using `as10x_rsp_parse()` here would be wrong. Values are always handled as 32-bit context payloads in visible code.
- Study notes: `stream_ctrl` in `as102_drv.c` uses context writes for LNA configuration before power-on.

## `sources/bpf-next/drivers/media/usb/as102/as10x_cmd_stream.c`
- Purpose: AS10x transport-stream control helpers: PID filter add/remove and firmware stream enable/disable.
- Important symbols: `as10x_cmd_add_PID_filter()`, `as10x_cmd_del_PID_filter()`, `as10x_cmd_start_streaming()`, `as10x_cmd_stop_streaming()`.
- Dependencies/integration: used by `as102_drv.c` feed-start/feed-stop logic and optional `ts_auto_disable` behavior.
- Risks: PID filter indices above 15 are forced to `0xFF`, delegating index assignment to firmware. `as10x_cmd_stop_streaming()` uses `int8_t error`, narrower than peers; probably harmless for current negative/zero semantics but inconsistent.
- Study notes: this layer is distinct from USB URB start/stop; both have to align for correct TS flow.

## `sources/bpf-next/drivers/media/usb/as102/as10x_handle.h`
- Purpose: abstract bus-ops contract for AS10x devices.
- Important symbols: `struct as102_priv_ops_t` defines callbacks for firmware upload, raw send/xfer, stream control, reset, memory read/write, and bulk EP2 reads.
- Dependencies/integration: implemented concretely by `as102_usb_drv.c`, consumed by driver/core/firmware/command code.
- Risks/study notes: several ops are optional or unused in visible subset (`send_cmd`, `reset_target`, `read_write`), so capability assumptions must be made carefully.

## `sources/bpf-next/drivers/media/usb/au0828/Kconfig`
- Purpose: build-time configuration for the AU0828 USB bridge family and optional analog/RC support.
- Important configuration: `VIDEO_AU0828` is the parent tristate; `VIDEO_AU0828_V4L2` gates analog V4L2 support; `VIDEO_AU0828_RC` gates remote-control support. The parent selects media-controller, I2C bitbang, EEPROM, vb2-vmalloc, and several demod/tuner helpers.
- Integration role: drives which source files are compiled in `Makefile` and which runtime subsystems are active.
- Risks/study notes: `VIDEO_AU0828_V4L2` depends on `VIDEO_DEV=y || VIDEO_DEV=VIDEO_AU0828`, so built-in/module combinations matter.

## `sources/bpf-next/drivers/media/usb/au0828/Makefile`
- Purpose: object composition for the AU0828 driver family.
- Important symbols/config: core always includes `core`, `i2c`, `cards`, and `dvb`; analog files `video`/`vbi` are only added when `CONFIG_VIDEO_AU0828_V4L2=y`, and RC only when `CONFIG_VIDEO_AU0828_RC=y`.
- Integration role: builds a monolithic `au0828.o` with optional analog and RC pieces.
- Risks/study notes: analog support is compiled only for the boolean `=y` case, not `=m`, matching the Kconfig dependency shape.

## `sources/bpf-next/drivers/media/usb/au0828/au0828-cards.c`
- Purpose: board database and board-specific setup for AU0828 devices.
- Important symbols: `au0828_boards[]` describes tuner type/address, analog inputs, IR presence, and I2C clocking; `au0828_usb_id_table[]` maps USB IDs to board numbers; `au0828_gpio_setup()` encodes per-board reset/power GPIO sequencing; `au0828_card_setup()` does EEPROM-based refinement.
- Dependencies/integration: used by probe in `au0828-core.c` and by analog/digital attach paths. References external subdevices `au8522`, tuner driver, and Hauppauge EEPROM parsing.
- Risks: board behavior is heavily table-driven; wrong `driver_info` or GPIO sequence breaks bring-up. `hvr950q_cs5340_audio()` shows shared-bus reset coupling between audio ADC and demod, so analog/digital transitions can be board-sensitive.
- Study notes: `hauppauge_eeprom()` mutates `dev->board.tuner_type` from EEPROM data, meaning table defaults are not always final.

## `sources/bpf-next/drivers/media/usb/au0828/au0828-cards.h`
- Purpose: numeric board identifiers for the AU0828 board table.
- Important symbols: `AU0828_BOARD_*` constants are used as `driver_info` values in the USB ID table and as switch keys across probe/setup paths.
- Dependencies/integration: shared by `au0828.h`, board setup, DVB attach, and tuner callback logic.
- Risks/study notes: numeric IDs must stay aligned with `au0828_boards[]`.

## `sources/bpf-next/drivers/media/usb/au0828/au0828-core.c`
- Purpose: AU0828 top-level USB driver core. It manages probe/disconnect, low-level bridge register access, media-device registration, suspend/resume orchestration, and global device lifetime.
- Important symbols: `au0828_readreg()` / `au0828_writereg()` over vendor USB control messages; `au0828_usb_probe()` and `au0828_usb_disconnect()`; media-controller helpers `au0828_media_device_init/register` and graph source arbitration callbacks under `CONFIG_MEDIA_CONTROLLER`.
- Dependencies/integration: coordinates I2C, analog V4L2, DVB, RC, and media-controller pieces. Probe initializes bridge power/GPIO/I2C/card setup before analog and DVB registration.
- Risks: media-controller source-sharing logic is nontrivial and stateful (`active_link`, owner/user/shareable semantics); regressions here would affect mixed audio/video/DVB use. Control-message receive path serializes on `dev->mutex`; callers must not bypass it.
- Study notes: interface 0 only is accepted; a high-speed USB check rejects slower links unless overridden by `disable_usb_speed_check`.

## `sources/bpf-next/drivers/media/usb/au0828/au0828-dvb.c`
- Purpose: DVB/ATSC side of AU0828, including frontend attach, transport start/stop, URB streaming, demux registration, and recovery from corrupted USB payloads.
- Important symbols: board-specific demod/tuner configs, `start_urb_transfer()` / `stop_urb_transfer()`, `urb_completion()`, feed handlers `au0828_dvb_start_feed()` / `stop_feed()`, restart worker `au0828_restart_dvb_streaming()`, and `au0828_set_frontend()` wrapper.
- Dependencies/integration: uses bridge register writes from core to control transport, attaches frontends/tuners over I2C, and feeds MPEG TS into `dvb_dmx_swfilter_packets()`.
- Risks: URB completion treats non-`0x47` TS sync at packet start as a hardware-misalignment condition and forces restart; this is useful recovery logic but could mask deeper transport issues. Buffer ownership depends on `preallocate_big_buffers`, making memory behavior module-parameter sensitive.
- Study notes: transport is bulk endpoint `0x83`; `au0828_start_transport()`/`stop_transport()` write bridge registers `0x608`-`0x60b` directly before/after URB submission.

## `sources/bpf-next/drivers/media/usb/au0828/au0828-i2c.c`
- Purpose: custom I2C master implementation over AU0828 bridge registers.
- Important symbols: status polling helpers (`i2c_wait_*`), transaction primitives `i2c_sendbytes()` / `i2c_readbytes()`, adapter callback `i2c_xfer()`, and adapter registration in `au0828_i2c_register()`.
- Dependencies/integration: uses `au0828_read/write` bridge-register access; exposes an `i2c_adapter` used by analog demod, tuners, EEPROM, RC decoder, and DVB frontend attach.
- Risks: combined write-then-read is marked `FIXME: Implement join handling correctly`, so repeated-start semantics are approximate. XC5000/XC5000C need clock slowdown, which is hardcoded and easy to regress if tuner detection changes.
- Study notes: zero-length messages are used for quick probe behavior; `i2c_scan` can enumerate devices at module load for debugging.

## `sources/bpf-next/drivers/media/usb/au0828/au0828-input.c`
- Purpose: AU0828 remote-control support, currently via AU8522’s built-in IR receiver and `rc-core`.
- Important symbols: `struct au0828_rc`, AU8522 register access helpers, raw decoder poller `au0828_get_key_au8522()`, delayed-work loop `au0828_rc_work()`, and registration/suspend/resume helpers.
- Dependencies/integration: rides on the AU0828 I2C adapter and exports raw IR events into `rc-core`. Integrated conditionally from core depending on board flags and `CONFIG_VIDEO_AU0828_RC`.
- Risks: decoding works around a hardware bug by synthesizing the first pulse based on inferred NEC/RC5 framing; only those protocols are explicitly supported by that hack. Polling continues on a timer, so disconnect-state checks are important.
- Study notes: registration probes I2C address `0x47`; supported keymap is board-specific, with visible handling for Hauppauge boards.

## `sources/bpf-next/drivers/media/usb/au0828/au0828-reg.h`
- Purpose: AU0828 bridge register and bitfield definitions.
- Important symbols: generic GPIO regs `REG_000`-`REG_003`, I2C regs `0x200`-`0x2ff`, audio ctrl `0x50c`, and associated trigger/status/clock-divider constants.
- Dependencies/integration: shared across core, board setup, I2C engine, and analog streaming code.
- Risks/study notes: many register names remain provisional; comments explicitly say meanings are only partially understood, so edits should stay conservative.

## `sources/bpf-next/drivers/media/usb/au0828/au0828-vbi.c`
- Purpose: vb2 queue operations for raw VBI capture.
- Important symbols: `vbi_queue_setup()`, `vbi_buffer_prepare()`, `vbi_buffer_queue()`, and exported `au0828_vbi_qops`.
- Dependencies/integration: plugs into the analog streaming path in `au0828-video.c`; start/stop streaming delegates to shared analog helpers.
- Risks/study notes: VBI buffer sizing is simple `width * height * 2`, matching how the isoc copy path peels interleaved data before video payload.

## `sources/bpf-next/drivers/media/usb/au0828/au0828-video.c`
- Purpose: analog video/VBI implementation for AU0828, including vb2 queues, V4L2 ioctls, isochronous USB streaming, input/tuner control, timeout recovery, and suspend/resume handling.
- Important symbols: isoc lifecycle `au0828_init_isoc()` / `au0828_uninit_isoc()`, copy path `au0828_isoc_copy()` plus `au0828_copy_video()` / `au0828_copy_vbi()`, analog stream control `au0828_analog_stream_enable/reset/disable`, V4L2 open/close/ioctl handlers, and registration `au0828_analog_register()`.
- Dependencies/integration: depends on the bridge register API, I2C-tunneled subdevices through V4L2 calls, media-controller hooks, and shared buffer types from `au0828.h`. Video and VBI share one underlying isoc stream and reference count via `streaming_users`.
- Risks: stream recovery includes a “greenscreen” heuristic that resets analog streaming if the copied frame looks bad; this is device-specific and fragile. Close-time logic tries not to power down shared tuner resources while DVB/ALSA may still use them, so multi-function coordination is delicate. Isochronous framing/parsing is highly format-specific.
- Study notes: the driver only exposes `V4L2_PIX_FMT_UYVY` at fixed 720x480 in visible code; format negotiation mostly clamps to that hardware path.

## `sources/bpf-next/drivers/media/usb/au0828/au0828.h`
- Purpose: master internal header for AU0828, defining device state, board descriptors, DVB/analog data structures, macros, and cross-file interfaces.
- Important symbols: `struct au0828_dev`, `struct au0828_board`, `struct au0828_dvb`, `struct au0828_usb_isoc_ctl`, `struct au0828_buffer`, and device-state / stream-state enums.
- Dependencies/integration: every AU0828 source file includes this; it is the contract binding USB core, I2C, analog, DVB, RC, and media-controller support.
- Risks: `struct au0828_dev` is large and shared across many subsystems; field ownership is spread across files, so lifecycle bugs are easy when extending it. Conditional members under `CONFIG_VIDEO_AU0828_V4L2` and `CONFIG_VIDEO_AU0828_RC` affect layout and call sites.
- Study notes: the `AUVI_INPUT(nr)` macro assumes a local `dev` symbol, so it is convenient but context-sensitive.

## `sources/bpf-next/drivers/media/usb/b2c2/Kconfig`
- Purpose: configuration for the B2C2 FlexCop USB DVB driver and optional debug support.
- Important configuration: `DVB_B2C2_FLEXCOP_USB` enables the USB driver; `DVB_B2C2_FLEXCOP_USB_DEBUG` enables module-controlled debug output and selects common FlexCop debug support.
- Integration role: governs compilation of `b2c2-flexcop-usb.o`.
- Risks/study notes: debug behavior is compile-time gated; without the debug config, the runtime `debug` parameter is effectively inert.

## `sources/bpf-next/drivers/media/usb/b2c2/Makefile`
- Purpose: single-object build description for the FlexCop USB driver.
- Important symbols/config: compiles `flexcop-usb.o` into `b2c2-flexcop-usb.o`; adds include path for shared FlexCop common headers.
- Integration role: this USB file is the whole module entry point for the visible subset.
- Risks/study notes: shared logic lives outside this subset in `drivers/media/common/b2c2/`.

## `sources/bpf-next/drivers/media/usb/b2c2/flexcop-usb.c`
- Purpose: USB transport layer for FlexCop II/IIb/III digital TV devices. It handles register access, V8 memory/flash access, I2C-over-USB requests, isochronous transport reception, and FlexCop-core hookup.
- Important symbols: low-level control helpers `flexcop_usb_readwrite_dw()`, `flexcop_usb_v8_memory_req()`, `flexcop_usb_i2c_req()`; transport parser `flexcop_usb_process_frame()`; URB handlers `flexcop_usb_urb_complete()`, `flexcop_usb_transfer_init()/exit()`; driver entry points `flexcop_usb_probe()` / `disconnect()`.
- Dependencies/integration: plugs into common FlexCop core via function pointers (`read_ibi_reg`, `write_ibi_reg`, `i2c_request`, `get_mac_addr`, `stream_control`) and uses shared helpers like `flexcop_pass_dmx_packets()` and SRAM configuration functions from unseen common code.
- Risks: `flexcop_usb_stream_control()` is effectively a stub returning 0, so actual stream enable/disable policy appears delegated elsewhere or incomplete in this subset. Isochronous frame parsing assumes 190-byte encapsulation with `0xff` header and TS sync at byte 2; transport format deviations will drop data. Several control-message paths require exact transfer length equality and collapse all mismatch cases to `-EIO`.
- Study notes: probe chooses USB interface altsetting 1 and validates an isochronous IN endpoint at index 0; transfer init allocates one large coherent buffer shared across multiple ISO URBs.

## `sources/bpf-next/drivers/media/usb/b2c2/flexcop-usb.h`
- Purpose: FlexCop USB-private definitions.
- Important symbols: transfer sizing constants (`B2C2_USB_FRAMES_PER_ISO`, `B2C2_USB_NUM_ISO_URB`), pipe macros, `struct flexcop_usb`, USB request enums, I2C function enums, utility enums, and V8 memory constants.
- Dependencies/integration: consumed by `flexcop-usb.c` and layered over common FlexCop core types.
- Risks/study notes: `struct flexcop_usb.data[80]` caps USB control-message payload sizes; callers explicitly check against it.

## `sources/bpf-next/drivers/media/usb/cx231xx/Kconfig`
- Purpose: Kconfig for the Conexant cx231xx USB capture family, including optional RC, ALSA, and DVB support.
- Important configuration: `VIDEO_CX231XX` is the parent tristate; `VIDEO_CX231XX_RC`, `VIDEO_CX231XX_ALSA`, and `VIDEO_CX231XX_DVB` add remote-control, audio, and digital TV pieces respectively. The parent selects V4L2, EEPROM, vb2-vmalloc, and core subdevices.
- Integration role: defines which cx231xx modules/objects are built and which satellite features are available.
- Risks/study notes: `VIDEO_CX231XX_RC` depends on `RC_CORE=y || RC_CORE=VIDEO_CX231XX`, so link-mode combinations matter.

## `sources/bpf-next/drivers/media/usb/cx231xx/Makefile`
- Purpose: object layout for cx231xx core, audio, and DVB modules.
- Important symbols/config: main `cx231xx.o` aggregates video, I2C, cards, core, AV core, MPEG-encoder support, PCB config, VBI, and optional RC input. Separate modules are built for ALSA (`cx231xx-alsa.o`) and DVB (`cx231xx-dvb.o`).
- Integration role: reflects a split architecture with a shared base module and optional companion modules.
- Risks/study notes: added include paths show explicit dependency on tuner and DVB frontend headers even in the build system.
