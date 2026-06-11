## `sources/bpf-next/drivers/media/usb/pwc/pwc.h`
- Purpose: central shared header for the Philips `pwc` USB webcam driver; defines protocol constants, camera capability bits, frame/buffer structures, per-device state, debug/logging macros, and cross-file function declarations.
- Important symbols: `PWC_VERSION`, codec selection macros (`DEVICE_USE_CODEC1/2/3`), USB transfer sizing (`MAX_ISO_BUFS`, `ISO_FRAMES_PER_DESC`, `ISO_BUFFER_SIZE`), decompressed frame cap `PWC_FRAME_SIZE`, control selector constants for luminance/chrominance/status/pan-tilt, and size enum `PSZ_*`.
- Core state: `struct pwc_device` owns V4L2 registration (`video_device`, `v4l2_device`), `vb2_queue`, queued buffer list plus lock ordering (`vb_queue_lock` before `v4l2_lock`), USB URBs, active fill buffer, image geometry, decompressor-private union (`dec1` vs `dec23`), and clustered V4L2 controls with cached sensor values.
- Dependencies/integration: ties the driver to USB, V4L2/vb2, optional evdev input, and external decompressor headers `pwc-dec1.h` / `pwc-dec23.h`; exports APIs expected from `pwc-misc.c`, `pwc-ctrl.c`, and `pwc-uncompress.c`.
- Risks/study notes: correctness depends heavily on lock ordering and the unplug rule that `udev` is set only with both mutexes held; control caching uses jiffies and can go stale if invalidation is mishandled elsewhere; the packed on-wire `pwc_raw_frame` layout and header/trailer sizes are ABI-relevant for decompression.

## `sources/bpf-next/drivers/media/usb/s2255/Kconfig`
- Purpose: build toggle for the Sensoray 2255 USB capture driver.
- Configuration: `config USB_S2255` is `tristate`, depends on `VIDEO_DEV`, and selects `VIDEOBUF2_VMALLOC`.
- Integration role: enables compilation of the `s2255drv` module and guarantees the vmalloc-backed vb2 memory backend required by the driver.
- Study note: no firmware dependency is declared here even though the driver source requires `f2255usb.bin`.

## `sources/bpf-next/drivers/media/usb/s2255/Makefile`
- Purpose: module wiring for the Sensoray 2255 driver.
- Important symbol: `obj-$(CONFIG_USB_S2255) += s2255drv.o`.
- Integration role: a single-object driver; all implementation lives in `s2255drv.c`.

## `sources/bpf-next/drivers/media/usb/s2255/s2255drv.c`
- Purpose: full V4L2/vb2/USB driver for Sensoray 2255/2257 multi-channel capture devices, including firmware loading, per-channel video nodes, DSP command protocol, ring buffering, and bulk-stream frame parsing.
- Important symbols/configuration: firmware file `f2255usb.bin`; four-channel topology via `MAX_CHANNELS`; format table `formats[]`; DSP command markers (`CMD_SET_MODE`, `CMD_START`, `CMD_STOP`, `CMD_STATUS`); firmware states `S2255_FW_*`; channel reverse map `G_chnmap`; V4L2 private control `V4L2_CID_S2255_COLORFILTER`.
- Integration role: `s2255_probe()` allocates device state, validates firmware trailer marker/version, initializes read pipe/system buffers, starts async firmware upload via timer/URB, then registers four V4L2 capture nodes in `s2255_probe_v4l()`. Streaming uses vb2 queues per channel while a shared USB bulk read pipe feeds `save_frame()` and `s2255_got_frame()`.
- Dependencies: Linux USB, firmware loader, V4L2 control/ioctl core, vb2-vmalloc, and device firmware semantics. Per-channel state is modeled in `struct s2255_vc`; shared transport/control in `struct s2255_dev`.
- Risks: `save_frame()`’s marker scan updates `pdata` but not `pdword`, so the search logic appears to keep inspecting stale 32-bit data; that is a concrete parser fragility in frame/response handling. The driver also mixes asynchronous firmware completion with open-time waits, so state transitions (`FW_FAILED`, `FW_LOADED_DSPWAIT`, `FW_SUCCESS`) are critical for avoiding open/probe races. Format changes call `s2255_set_mode()` even when the return value is ignored in some paths.
- Study notes: `s2255_fillbuff()` converts planar 4:2:2 to packed YUYV/UYVY in software; JPEG/MJPEG expose variable payload sizes via `vb2_set_plane_payload()`. `get_transfer_size()` is the size budget function to understand DSP output and 4K USB block padding. Video-status support and color-filter control are gated by DSP firmware revision.

## `sources/bpf-next/drivers/media/usb/siano/Kconfig`
- Purpose: build option for Siano SMS1xxx USB mobile-DTV receivers.
- Configuration: `config SMS_USB_DRV` is `tristate`, depends on `DVB_CORE && HAS_DMA`, tolerates `RC_CORE` either way, selects `MEDIA_COMMON_OPTIONS` and `SMS_SIANO_MDTV`.
- Integration role: turns on the USB transport layer for Siano devices that register into the broader `smscore` stack.

## `sources/bpf-next/drivers/media/usb/siano/Makefile`
- Purpose: build rules for the Siano USB transport driver.
- Important symbols: `obj-$(CONFIG_SMS_USB_DRV) += smsusb.o`; adds include path for shared Siano headers under `drivers/media/common/siano`.
- Integration role: `smsusb.c` depends on common Siano core/card headers not located in the same directory.

## `sources/bpf-next/drivers/media/usb/siano/smsusb.c`
- Purpose: USB transport/firmware loader for Siano SMS1xxx receivers, handing received messages to `smscore` and optionally registering a media controller device.
- Important symbols: USB buffer sizes `USB1_BUFFER_SIZE` / `USB2_BUFFER_SIZE`, URB pool sizes `MAX_BUFFERS` / `MAX_URBS`, device state enum `SMSUSB_*`, and firmware lookup helpers (`smsusb1_fw_lkup`, `sms_get_fw_name`, `smsusb1_load_firmware`).
- Integration role: `smsusb_probe()` handles cold Stellar ROM devices by loading firmware and expecting re-enumeration; warm devices go through `smsusb_init_device()`, which discovers endpoints, configures `smsdevice_params_t`, registers with `smscore`, allocates URBs, starts streaming, and starts the core device.
- Dependencies: Siano core APIs (`smscore_register_device`, `smscore_start_device`, `smscore_getbuffer`, `smscore_onresponse`), shared board metadata from `sms-cards.h`, endianness fixups from `smsendian.h`, USB bulk messaging, and optional media-controller registration.
- Risks: suspend/resume state handling is thin; `smsusb_suspend()` sets `state = SMSUSB_SUSPENDED`, but `smsusb_resume()` restarts URBs without restoring `SMSUSB_ACTIVE`, which may block later `smsusb_sendrequest()` calls. Response handling depends on split-message alignment flags and manual header relocation, so malformed headers can corrupt buffer interpretation. Worker-based URB resubmission means shutdown paths must fully quiesce URBs and queued work.
- Study notes: `smsusb_onresponse()` is the key receive path; understand `MSG_HDR_FLAG_SPLIT_MSG` and `response_alignment` if studying firmware protocol quirks. Device family selection is board-type driven: `SMS_STELLAR` uses mode-detect/setmode handlers and smaller buffers, while later families enable `SMS_DEVICE_FAMILY2`.

## `sources/bpf-next/drivers/media/usb/stk1160/Kconfig`
- Purpose: build option for STK1160 USB analog video capture support.
- Configuration: `config VIDEO_STK1160` is `tristate`, depends on `VIDEO_DEV && I2C`, selects `VIDEOBUF2_VMALLOC` and `VIDEO_SAA711X`.
- Integration role: enables the STK1160 core plus its external SAA711x decoder dependency; audio capture is explicitly delegated to `snd-usb-audio`.

## `sources/bpf-next/drivers/media/usb/stk1160/Makefile`
- Purpose: object composition for the STK1160 driver.
- Important symbols: `stk1160-y := stk1160-core.o stk1160-v4l.o stk1160-video.o stk1160-i2c.o stk1160-ac97.o`, then `obj-$(CONFIG_VIDEO_STK1160) += stk1160.o`.
- Integration role: splits the driver cleanly into USB core, V4L2/vb2 front-end, isochronous transport, I2C bridge, and AC97 setup.

## `sources/bpf-next/drivers/media/usb/stk1160/stk1160-ac97.c`
- Purpose: AC97 codec setup for STK1160 boards that expose external audio hardware.
- Important symbols: `stk1160_ac97_wait_transfer_complete()`, `stk1160_write_ac97()`, optional debug-only `stk1160_read_ac97()` / `stk1160_ac97_dump_regs()`, capability probes `stk1160_has_audio()` / `stk1160_has_ac97()`.
- Integration role: `stk1160_ac97_setup()` is called from core probe after video routing is initialized; it resets the AC97 interface, configures 16-bit stereo data, and programs fixed mixer/record-select defaults.
- Dependencies: low-level register I/O helpers from `stk1160-core.c` and register constants from `stk1160-reg.h`.
- Risks/study notes: transfer completion is polled with a fixed timeout and ignored on write call sites after logging, so audio initialization failures do not abort probe. Capability detection depends on strap bits in `STK1160_POSV_L`, making hardware-variant behavior important.

## `sources/bpf-next/drivers/media/usb/stk1160/stk1160-core.c`
- Purpose: USB probe/disconnect logic and foundational register access for the STK1160 driver.
- Important symbols: module param `input`; device ID table `{0x05e1,0x0408}`; `stk1160_read_reg()` / `stk1160_write_reg()` vendor-control helpers; `stk1160_select_input()`; `stk1160_reg_reset()` register script; `stk1160_scan_usb()` bandwidth/endpoint survey.
- Integration role: `stk1160_probe()` rejects USB audio-class interfaces, scans alternate settings for isochronous video bandwidth, allocates `struct stk1160`, initializes vb2/V4L2/I2C, attaches an SAA7115-family subdevice, resets hardware, selects default input, runs AC97 setup, and finally registers the V4L2 node.
- Dependencies: USB control transfers, V4L2 core, vb2, custom I2C bridge, SAA7115 subdevice API, and helpers exported by other STK1160 compilation units.
- Risks: `stk1160_read_reg()` allocates a byte buffer per register read, which is inefficient on hot paths. Probe/teardown correctness depends on deferred `v4l2_device.release = stk1160_release`; disconnect explicitly nulls `dev->udev` so in-flight operations must treat that as the hardware-gone signal.
- Study notes: `stk1160_scan_usb()` computes effective high-speed packet sizes with `hb_mult()`, which is essential for understanding alternate-setting selection and later isochronous allocation behavior.

## `sources/bpf-next/drivers/media/usb/stk1160/stk1160-i2c.c`
- Purpose: software I2C master implementation over STK1160 serial-interface registers.
- Important symbols: module param `i2c_debug`; busy-wait helper `stk1160_i2c_busy_wait()`; single-register read/write primitives; `stk1160_i2c_xfer()` implementing limited SMBus-like transactions; adapter templates `algo` and `adap_template`.
- Integration role: `stk1160_i2c_register()` exposes an `i2c_adapter` used by the core to attach the SAA7115-family decoder; register programming also sets the I2C clock divider.
- Dependencies: low-level STK1160 USB register I/O and Linux I2C core.
- Risks: error propagation in `stk1160_i2c_xfer()` is suspect because the `err:` path returns `num` instead of the negative `rc`, which can make failed transfers appear successful. Transaction support is intentionally narrow: only presence probes, single-byte subaddress reads, and two-byte writes are accepted.
- Study notes: this file is the bridge between USB register protocol and the external analog decoder subdevice; understanding supported message shapes explains what subdevices can be attached safely.

## `sources/bpf-next/drivers/media/usb/stk1160/stk1160-reg.h`
- Purpose: symbolic register map and bit definitions for the STK1160 ASIC.
- Important symbols: GPIO/control blocks (`STK1160_GCTRL`, `STK1160_RMCTL`), strap bits (`STK1160_POSV_L_*`), decimation registers (`STK1160_DMCTRL*` and bitfields), capture window registers (`STK116_CFSPO*`, `STK116_CFEPO*`), serial/I2C registers, PLL/timing registers, and AC97 registers/bits.
- Integration role: shared hardware ABI contract for all STK1160 source files.
- Study notes: decimation and capture-window registers are central to V4L2 format/standard programming; AC97 and strap fields are used for optional audio setup and capability detection.

## `sources/bpf-next/drivers/media/usb/stk1160/stk1160-v4l.c`
- Purpose: V4L2 ioctls, vb2 queue operations, format/standard negotiation, input switching, and stream start/stop orchestration for STK1160.
- Important symbols: module param `keep_buffers`; supported format table with only `V4L2_PIX_FMT_UYVY`; decimation helpers `stk1160_try_fmt()` / `stk1160_set_fmt()` / `div_round_integer()`; alternate-setting selector `stk1160_set_alternate()`.
- Integration role: `stk1160_video_register()` creates the `/dev/video*` node and default NTSC/UYVY configuration. Streaming paths bridge vb2 with isochronous transport helpers from `stk1160-video.c` and subdevice control via `v4l2_device_call_all()`.
- Dependencies: V4L2 core/ioctl/vb2, SAA7115 subdevice routing and standard control, USB alternate-setting changes, and shared `struct stk1160`.
- Risks: input changes via `vidioc_s_input()` are applied immediately and do not check queue busy/streaming state. Decimation logic only supports sizes that map to hardware unit-count constraints; callers asking for arbitrary sizes are silently quantized to realizable dimensions.
- Study notes: `stk1160_start_streaming()` must set the USB alternate setting before URB allocation/submission; that ordering is explicitly called out as required. `keep_buffers` is a fragmentation/performance knob affecting whether isoc buffers are retained across stop/start.

## `sources/bpf-next/drivers/media/usb/stk1160/stk1160-video.c`
- Purpose: isochronous USB transport, packet parsing, field/frame assembly, and URB lifecycle for STK1160 video streaming.
- Important symbols: module param `debug`; buffer helpers `stk1160_next_buffer()` / `stk1160_buffer_done()`; packet copier `stk1160_copy_video()`; parser `stk1160_process_isoc()`; URB management `stk1160_alloc_isoc()`, `stk1160_cancel_isoc()`, `stk1160_free_isoc()`, `stk1160_uninit_isoc()`.
- Integration role: this is the data path behind `stk1160_start_streaming()` and `stk1160_stop_streaming()` from `stk1160-v4l.c`; it converts isochronous packets into interlaced UYVY frames queued through vb2.
- Dependencies: USB isochronous APIs, vb2 buffer objects, and state in `struct stk1160`.
- Risks: framing relies on packet marker bytes `0xc0` / `0x80`; if the incoming standard is misdetected or stream markers drift, the copy logic logs many bounds warnings and can drop/garble frames. URB allocation intentionally tolerates fewer buffers than requested, which helps low-memory systems but complicates throughput expectations.
- Study notes: field interlacing is reconstructed manually by alternating line destinations; `buf->odd` and `buf->pos` are the key state. `URB_NO_TRANSFER_DMA_MAP` plus `usb_alloc_noncoherent()` makes the transport path DMA-sensitive.

## `sources/bpf-next/drivers/media/usb/stk1160/stk1160.h`
- Purpose: shared internal header for the STK1160 driver.
- Important symbols: version constants, isoc sizing (`STK1160_NUM_PACKETS`, `STK1160_NUM_BUFS`, `STK1160_MIN_PKT_SIZE`), endpoint constants, V4L2 buffer limits, logging macros, and all core structs (`stk1160_buffer`, `stk1160_urb`, `stk1160_isoc_ctl`, `stk1160_fmt`, `stk1160`).
- Integration role: defines the state shared across core/V4L2/video/I2C/AC97 compilation units and prototypes all exported internal helpers.
- Risks/study notes: endpoint addresses are hard-coded (`STK1160_EP_VIDEO`, `STK1160_EP_AUDIO`) with a TODO noting they should be discovered dynamically; the main device struct carries both V4L2 and experimental sound-related fields, but only video/i2c/ac97 paths are visible in this prompt.

## `sources/bpf-next/drivers/media/usb/ttusb-budget/Kconfig`
- Purpose: build option for Technotrend/Hauppauge Nova-USB “budget” DVB adapters.
- Configuration: `config DVB_TTUSB_BUDGET` is `tristate`, depends on `DVB_CORE && USB && I2C && PCI`, and auto-selects a broad set of frontend/LNB drivers when `MEDIA_SUBDRV_AUTOSELECT` is enabled.
- Integration role: enables a USB DVB transport driver that relies on external demod/tuner frontend modules.

## `sources/bpf-next/drivers/media/usb/ttusb-budget/Makefile`
- Purpose: build rules for the TTUSB budget DVB driver.
- Important symbols: `obj-$(CONFIG_DVB_TTUSB_BUDGET) += dvb-ttusb-budget.o`; adds frontend include path from `drivers/media/dvb-frontends`.
- Integration role: single source file with direct dependencies on multiple frontend headers.

## `sources/bpf-next/drivers/media/usb/ttusb-budget/dvb-ttusb-budget.c`
- Purpose: DVB USB driver for Technotrend/Hauppauge Nova-USB devices, covering firmware boot, command/I2C tunneling, isochronous mux-stream reception, demux integration, LNB control, and per-product frontend attachment.
- Important symbols: USB transfer sizing (`ISO_BUF_COUNT`, `FRAMES_PER_ISO_BUF`, `ISO_FRAME_SIZE`), firmware name `ttusb-budget/dspbootcode.bin`, command sizes `MAX_SEND` / `MAX_RCV`, core state `struct ttusb`, and many tuner/frontend config blocks for DVB-S/C/T variants.
- Integration role: `ttusb_probe()` allocates device state, sets up interfaces/pipes, allocates iso URBs, initializes the controller and DSP, registers DVB adapter + I2C adapter + demux/net, then attaches the appropriate frontend in `frontend_init()`. Active feeds program TTUSB channels and start isochronous transport.
- Dependencies: Linux USB/I2C/DVB frameworks, firmware loader, and frontend drivers such as `stv0299`, `tda1004x`, `ves1820`, `stv0297`, `cx22700`, `tda8083`, plus optional `lnbp21`.
- Risks: `ttusb_cmd()` appears to copy in the wrong direction (`memcpy(data, ttusb->send_buf, len)`) before sending `ttusb->send_buf`, which would overwrite the caller buffer rather than populate the outbound command buffer. Stream parsing is highly stateful (`mux_state`, `muxpack_len`, checksums, counter continuity), so any framing bug or short read can desynchronize the whole mux parser.
- Study notes: hardware-section filtering and some tone/DiSEqC support are intentionally compiled out or incomplete. The receive path parses a proprietary mux format and ultimately feeds software demux via `dvb_dmx_swfilter_packets()`, so `ttusb_process_frame()` / `ttusb_process_muxpack()` are the key protocol-decoding functions.

## `sources/bpf-next/drivers/media/usb/ttusb-dec/Kconfig`
- Purpose: build option for TechnoTrend/Hauppauge DEC2000/DEC3000 USB decoder-based DVB devices.
- Configuration: `config DVB_TTUSB_DEC` is `tristate`, depends on `DVB_CORE && USB && INPUT && PCI`, and selects `CRC32`.
- Integration role: documents external firmware requirements for three DEC variants and enables both transport driver and frontend shim.
- Study note: firmware retrieval is expected from `scripts/get_dvb_firmware`, matching the source’s runtime firmware checks.

## `sources/bpf-next/drivers/media/usb/ttusb-dec/Makefile`
- Purpose: build rules for DEC transport plus its frontend shim.
- Important symbols: `obj-$(CONFIG_DVB_TTUSB_DEC) += ttusb_dec.o ttusbdecfe.o`.
- Integration role: transport/control logic and the pseudo-frontend driver are split across two objects.

## `sources/bpf-next/drivers/media/usb/ttusb-dec/ttusb_dec.c`
- Purpose: USB/DVB driver for TTUSB DEC set-top-box-style devices, including firmware boot, command/result channels, isochronous PVA/section transport, PES-to-TS repackaging, DVB demux/net integration, and optional IR remote support.
- Important symbols: pipe numbers (`COMMAND_PIPE`, `RESULT_PIPE`, `IN_PIPE`, `OUT_PIPE`, `IRQ_PIPE`), packet sizing (`COMMAND_PACKET_SIZE`, `ARM_PACKET_SIZE`, `ISO_*`), model enum `TTUSB_DEC*`, packet parser state (`packet_state`, `packet_type`, `next_packet_id`), and remote key table `rc_keys[]`.
- Integration role: `ttusb_dec_probe()` sets model from USB ID, initializes USB paths and ISO/IRQ URBs, probes/boots the STB firmware if needed, registers DVB infrastructure, attaches a DVB-T or DVB-S frontend via `ttusbdecfe_*_attach()`, initializes filters/workqueues, switches the device to the streaming interface, and optionally enables IR.
- Dependencies: USB bulk/int/isoc transfers, firmware loader with CRC validation, DVB adapter/demux/dmxdev/net/frontend subsystems, Linux input layer for IR, and helper frontend shim in `ttusbdecfe.c`.
- Risks: several behaviors are firmware-protocol sensitive, especially command sequencing, interface switching, and packet parsing of custom PVA/section containers. The bottom-half queue stores copied ISO frames in a linked list processed by system workqueue; under sustained load, backlog growth is possible. Playback support is version-gated but not fully visible here.
- Study notes: `ttusb_dec_boot_dsp()` validates both a file CRC32 over the first 56 bytes and a whole-image CRC16 before uploading chunked DSP code. `ttusb_dec_process_pva()` is the key place where device-native PVA is either passed through or transformed into TS via `dvb_filter_pes2ts()` for audio/video feeds.

## `sources/bpf-next/drivers/media/usb/ttusb-dec/ttusbdecfe.c`
- Purpose: frontend shim presenting DEC device tuning/status functionality through standard DVB frontend ops for DVB-T and DVB-S models.
- Important symbols: `struct ttusbdecfe_state`, LOF constants `LOF_HI` / `LOF_LO`, command-backed tuning/status handlers (`ttusbdecfe_dvbt_set_frontend`, `ttusbdecfe_dvbt_read_status`, `ttusbdecfe_dvbs_set_frontend`, `ttusbdecfe_dvbs_diseqc_send_master_cmd`, voltage/tone setters), and exported attach helpers.
- Integration role: wraps the transport driver’s `send_command` callback from `ttusbdecfe_config` so the higher-level `ttusb_dec.c` driver can register a frontend without a dedicated demod driver.
- Dependencies: DVB frontend core and the command transport supplied by `ttusb_dec.c`.
- Risks: DVB-S `read_status()` always reports full lock, so lock quality/status is synthetic rather than measured. DVB-T tuning only programs frequency in the visible command payload and ignores bandwidth/constellation/FEC details from `dtv_property_cache`.
- Study notes: the frontend is effectively a protocol adapter, not a hardware demod implementation; most real work is delegated to opaque device firmware commands `0x71`/`0x72`/`0x73`.

## `sources/bpf-next/drivers/media/usb/ttusb-dec/ttusbdecfe.h`
- Purpose: public internal interface between the DEC USB transport driver and its frontend shim.
- Important symbols: `struct ttusbdecfe_config` with a single `send_command` callback; exported attach prototypes `ttusbdecfe_dvbs_attach()` and `ttusbdecfe_dvbt_attach()`.
- Integration role: keeps frontend logic transport-agnostic by routing all hardware interaction through the callback.
- Study note: this is a narrow API boundary; no transport state leaks into the frontend implementation beyond command submission.

## `sources/bpf-next/drivers/media/usb/usbtv/Kconfig`
- Purpose: build option for USBTV007 analog capture support.
- Configuration: `config VIDEO_USBTV` is `tristate`, depends on `VIDEO_DEV && SND`, selects `SND_PCM` and `VIDEOBUF2_VMALLOC`.
- Integration role: indicates the driver has both video and audio pieces and needs PCM plus vmalloc-backed vb2 buffers.

## `sources/bpf-next/drivers/media/usb/usbtv/Makefile`
- Purpose: object composition for the USBTV007 driver.
- Important symbols: `usbtv-y := usbtv-core.o usbtv-video.o usbtv-audio.o`; `obj-$(CONFIG_VIDEO_USBTV) += usbtv.o`.
- Integration role: splits implementation into USB core, video, and audio components, but only build metadata is visible here.
