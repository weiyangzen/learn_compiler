## `sources/bpf-next/drivers/media/platform/via/via-camera.h`
- Purpose: pure register/bitfield header for a VIA capture engine; no logic, just MMIO offsets and masks for interrupt control, capture interface setup, scaling, VBI/video buffers, strides, TS error counters.
- Important symbols: `VCR_INTCTRL`, `VCR_TSC`, `VCR_CAPINTC`, `VCR_VBUF{1,2,3}`, `VCR_VSTRIDE`; comments document field semantics, including input bus mode selection, byte ordering, deinterlace mode, filter selection, FIFO thresholds, and the “second capture engine = +0x1000” rule.
- Integration/risk/study notes: consumers must compose masks correctly and shift stride fields (`VCR_VS_STRIDE_SHIFT`); several comments show uncertainty or hardware quirks (`WTF "bit stream selection"`, non-functional DMA method), so any caller should treat some fields as poorly specified hardware ABI.

## `sources/bpf-next/drivers/media/platform/video-mux.c`
- Purpose: V4L2 subdevice implementing a graph-controlled video input mux backed by the generic mux-control framework; one source pad, N sink pads, with link state selecting the active input.
- Important symbols/deps: `struct video_mux`, `video_mux_link_setup()`, `video_mux_s_stream()`, `video_mux_set_format()`, async notifier helpers, `mux_control_try_select()/deselect()`, `v4l2_create_fwnode_links()`. `video_mux_format_mbus_default` seeds all pads with a 1x1 `MEDIA_BUS_FMT_Y8_1X8` format.
- Integration/risk/study notes: the active sink pad is single-owner (`-EBUSY` if another is already enabled); source format mirrors the active sink; `s_stream` forwards to the upstream subdev found through the active sink link. Main risks are graph configuration errors (`-ENOLINK`, non-subdev upstream), and format behavior is intentionally permissive except for rejecting LVDS/vendor-specific mbus codes by coercing to `Y8_1X8`.

## `sources/bpf-next/drivers/media/platform/xilinx/Kconfig`
- Purpose: build-time feature gating for Xilinx media platform drivers.
- Important config: umbrella `VIDEO_XILINX` selects media-controller/subdev/VB2/FWNODE infrastructure; leaf tristates expose `VIDEO_XILINX_CSI2RXSS`, `VIDEO_XILINX_TPG`, and `VIDEO_XILINX_VTC`, with `TPG` selecting `VIDEO_XILINX_VTC`.
- Integration/risk/study notes: all Xilinx IP drivers here depend on OF-based graph description and DMA-capable systems; the Kconfig makes the composite stack modular and composable but requires correct kernel config layering.

## `sources/bpf-next/drivers/media/platform/xilinx/Makefile`
- Purpose: object composition for the Xilinx media stack.
- Important symbols: `xilinx-video-objs += xilinx-dma.o xilinx-vip.o xilinx-vipp.o`; standalone modules for `xilinx-csi2rxss.o`, `xilinx-tpg.o`, `xilinx-vtc.o`.
- Integration/risk/study notes: `CONFIG_VIDEO_XILINX` builds the composite core plus shared helpers; other IP blocks are separate subdev drivers and depend on that shared base only indirectly through headers/APIs.

## `sources/bpf-next/drivers/media/platform/xilinx/xilinx-csi2rxss.c`
- Purpose: V4L2 subdevice driver for Xilinx MIPI CSI-2 RX Subsystem, exposing one sink and one source pad and controlling CSI receiver registers, clocks, reset GPIO, interrupts, and DT-derived format/lane configuration.
- Important symbols/deps: register map macros (`XCSI_*`), event table `xcsi2rxss_events`, datatype↔mbus LUT `xcsi2dt_mbus_lut`, state struct `xcsi2rxss_state`, stream control (`xcsi2rxss_start_stream/stop_stream/s_stream`), format ops, IRQ handler, OF parser requiring `xlnx,csi-pxl-format`, `xlnx,vfb`, optional `xlnx,en-csi-v2-0`, `xlnx,en-vcx`, `xlnx,en-active-lanes`; uses `xilinx-vip.h`, V4L2 async, media graph, bulk clocks, GPIO reset.
- Integration/risk/study notes: format negotiation is constrained by fixed hardware datatype, with RAW8 treated specially; start order is core enable → soft reset → IRQ enable → upstream `s_stream(1)`. Risks: error path does not obviously guard `state->rsubdev` against NULL before `v4l2_subdev_call`, SLBF interrupt forcibly disables the core and requires a later hard reset, and supported datatype/mbus mappings are partial (`0` entries for unsupported codes).

## `sources/bpf-next/drivers/media/platform/xilinx/xilinx-dma.c`
- Purpose: DMA-backed V4L2 video node implementation for Xilinx video pipelines, bridging media graph subdevices to vb2 capture/output queues and DMAengine interleaved transfers.
- Important symbols/deps: `xvip_pipeline_*` for shared pipeline validation/stream counting, `xvip_dma_buffer`, vb2 ops (`queue_setup`, `buf_queue`, `start/stop_streaming`), ioctl ops, format helpers `__xvip_dma_try_format()` and `xvip_dma_verify_format()`, `dmaengine_prep_interleaved_dma()`. Depends on `xilinx-dma.h`, `xilinx-vip.h`, `xilinx-vipp.h`, V4L2/vb2, and DMAengine.
- Integration/risk/study notes: capture/output nodes share a pipeline-wide stream counter so the graph only starts when all DMA endpoints are ready; format is validated against the remote subdev before streaming. Risks include strict format equality checks causing `-EINVAL`, no explicit rollback if `xvip_pipeline_set_stream(pipe, true)` were ever to fail because its return is ignored, and buffer completion assumes a single-plane contiguous payload sized by current format.

## `sources/bpf-next/drivers/media/platform/xilinx/xilinx-dma.h`
- Purpose: public interface for the Xilinx DMA/video-node layer.
- Important symbols: `struct xvip_pipeline` (media pipeline, lock, use/stream counts, output DMA), `struct xvip_dma` (video node, pad, format state, vb2 queue, DMA channel, interleaved template), `to_xvip_pipeline()`, `to_xvip_dma()`, and init/cleanup prototypes.
- Integration/risk/study notes: this header is the contract between composite graph management (`xilinx-vipp.c`) and DMA execution (`xilinx-dma.c`); callers rely on embedded ownership and lock layout, so ABI changes here ripple widely.

## `sources/bpf-next/drivers/media/platform/xilinx/xilinx-tpg.c`
- Purpose: V4L2 subdevice driver for the Xilinx Test Pattern Generator, supporting passthrough or internally generated patterns, optional VTC timing generation, and a large control surface.
- Important symbols/deps: `struct xtpg_device`, pattern/timing register macros, `xtpg_s_stream()`, pad format ops, `xtpg_s_ctrl()` for Xilinx-specific controls, `xtpg_parse_of()` validating one- or two-port topology and consistent DT format, optional `xvtc_of_get()` and `timing` GPIO. Uses shared helpers from `xilinx-vip.h` and `xilinx-vtc.h`.
- Integration/risk/study notes: in two-pad mode, source mirrors sink; during streaming the driver locks the pattern mode choice to prevent switching between passthrough and test generation. Risks are mostly DT/topology driven: mismatched in/out formats or unexpected port counts fail probe; Bayer handling is runtime-adjustable only for recognized Bayer codes.

## `sources/bpf-next/drivers/media/platform/xilinx/xilinx-vip.c`
- Purpose: shared utility implementation for Xilinx video IP blocks: format tables, DT-to-format mapping, register bit helpers, resource init/cleanup, and generic subdev pad enumeration helpers.
- Important symbols: `xvip_video_formats[]`, `xvip_get_format_by_code()`, `xvip_get_format_by_fourcc()`, `xvip_of_get_format()`, `xvip_set_format_size()`, `xvip_clr_or_set()`, `xvip_clr_and_set()`, `xvip_init_resources()`, `xvip_enum_mbus_code()`, `xvip_enum_frame_size()`.
- Integration/risk/study notes: all higher-level Xilinx drivers reuse this as their common hardware/format vocabulary. Risks: the format table is intentionally small, so unsupported DT combinations return `-EINVAL`; `xvip_init_resources()` enables the clock unconditionally and callers are responsible for cleanup.

## `sources/bpf-next/drivers/media/platform/xilinx/xilinx-vip.h`
- Purpose: shared register definitions, inline MMIO helpers, common structs, and helper prototypes for Xilinx video IP drivers.
- Important symbols: global min/max size constants, standard sink/source pad IDs, control/timing register macros, `struct xvip_device`, `struct xvip_video_format`, inline helpers for read/write/set/clear/reset/start/stop/suspend/resume/frame size/version print.
- Integration/risk/study notes: this header defines the common ABI all Xilinx subdevice drivers assume. Study it first to understand register conventions, start/reset behavior, and the shared meaning of pad indices and frame-size programming.

## `sources/bpf-next/drivers/media/platform/xilinx/xilinx-vipp.c`
- Purpose: composite driver that owns the Xilinx media device/V4L2 device, discovers graph-connected subdevices and DMA endpoints from DT, registers async notifiers, and materializes media links.
- Important symbols/deps: `struct xvip_graph_entity`, graph parse/build helpers (`xvip_graph_parse_one`, `xvip_graph_build_one`, `xvip_graph_build_dma`), notifier callbacks, DMA init via `xvip_dma_init()`, V4L2/media device init/cleanup. Depends heavily on OF graph, `v4l2_fwnode_parse_link()`, and `xilinx-dma.h`.
- Integration/risk/study notes: this is the graph orchestrator tying subdev IP blocks and DMA nodes into a usable media topology. Risks are mostly DT consistency errors: invalid port numbers, missing remote entities, missing `ports` node, or empty subdev graph all abort bring-up.

## `sources/bpf-next/drivers/media/platform/xilinx/xilinx-vipp.h`
- Purpose: small definition header for the Xilinx composite device.
- Important symbols: `struct xvip_composite_device` holding `v4l2_dev`, `media_dev`, physical `dev`, async notifier, DMA list, and aggregated `v4l2_caps`.
- Integration/risk/study notes: this is the ownership root shared across graph parsing and DMA node creation; most lifecycle flows in `xilinx-vipp.c` and `xilinx-dma.c` hang off this struct.

## `sources/bpf-next/drivers/media/platform/xilinx/xilinx-vtc.c`
- Purpose: driver for the Xilinx Video Timing Controller, mainly exposing generator start/stop services to other drivers and registering itself in a global list for phandle lookup.
- Important symbols/deps: extensive VTC register macros, `struct xvtc_device`, `xvtc_generator_start()`, `xvtc_generator_stop()`, `xvtc_of_get()/xvtc_put()`, `xvtc_register_device()`, probe/remove paths using `xvip_init_resources()`. Shared by TPG through `xilinx-vtc.h`.
- Integration/risk/study notes: there is no V4L2 node here; it is a support component discovered by other IP blocks via `xlnx,vtc`. Risks: `xvtc_of_get()` depends on prior probe/registration and returns `-EPROBE_DEFER` until available; `xvtc_put()` is a no-op, so lifetime is global-driver-managed.

## `sources/bpf-next/drivers/media/platform/xilinx/xilinx-vtc.h`
- Purpose: exported interface for the VTC helper driver.
- Important symbols: size limits `XVTC_MAX_HSIZE/VSIZE`, `struct xvtc_config`, and service prototypes `xvtc_of_get()`, `xvtc_put()`, `xvtc_generator_start()`, `xvtc_generator_stop()`.
- Integration/risk/study notes: consumers only see timing-generator functionality, not detector internals; the config struct encodes exact horizontal/vertical timing boundaries expected by `xvtc_generator_start()`.

## `sources/bpf-next/drivers/media/radio/Kconfig`
- Purpose: build-time menu for radio adapters, spanning USB, PCI, I2C, ISA, and helper/framework options.
- Important config: top-level `RADIO_ADAPTERS`, nested ISA menu `V4L_RADIO_ISA_DRIVERS`, umbrella/helper symbols like `RADIO_TEA575X` and `RADIO_ISA`, and per-driver options including fixed I/O port choices, probe toggles, and mute-frequency parameters.
- Integration/risk/study notes: many legacy drivers are hard-wired to board-specific ports or subsystem dependencies; Kconfig is part of their runtime behavior because default ports, probe enablement, and helper selection are baked into compile-time choices.

## `sources/bpf-next/drivers/media/radio/Makefile`
- Purpose: object list for all radio drivers in this directory.
- Important symbols: per-config `obj-*` rules, composite `shark2-objs`, subdirectory inclusion for `si470x/` and `si4713/`, and helper modules like `tea575x.o` and `radio-isa.o`.
- Integration/risk/study notes: confirms which sources are standalone drivers versus frameworks/helpers; alphabetical note implies maintenance expectation for config ordering.

## `sources/bpf-next/drivers/media/radio/dsbr100.c`
- Purpose: USB FM radio receiver driver for D-Link DSB-R100 / Gemtek USB Radio 21, exposing a simple V4L2 radio+tuner node while leaving audio transport to analog wiring.
- Important symbols/deps: `struct dsbr100_device`, USB vendor commands `DSB100_TUNE`/`DSB100_ONOFF`, frequency conversion in `dsbr100_setfreq()`, status via `dsbr100_getstat()`, mute control through `V4L2_CID_AUDIO_MUTE`, USB suspend/resume/disconnect lifecycle.
- Integration/risk/study notes: signal strength is fake and stereo status doubles as station detect; muted state suppresses tune writes until re-enabled. Risks are vendor-protocol opacity and limited telemetry, acknowledged in comments.

## `sources/bpf-next/drivers/media/radio/lm7000.h`
- Purpose: tiny inline programming helper for Sanyo LM7000 tuner chips used by multiple ISA radio drivers.
- Important symbols: pin masks `LM7000_DATA/CLK/CE`, band-step constants, and `lm7000_set_freq()` which converts a V4L2-style frequency to a 24-bit serial word and clocks it out through a driver-supplied `set_pins()` callback.
- Integration/risk/study notes: this is effectively a hardware ABI shim reused by board-specific drivers; correctness depends entirely on each board’s pin mapping callback and timing via `udelay(2)`.

## `sources/bpf-next/drivers/media/radio/radio-aimslab.c`
- Purpose: ISA V4L2 radio driver for AIMSlab RadioTrack/RadioReveal, implemented on top of the generic `radio-isa` framework.
- Important symbols/deps: `struct rtrack`, board-specific pin mapping in `rtrack_set_pins()`, LM7000-based tuning via `rtrack_s_frequency()`, analog volume/mute sequencing in `rtrack_s_mute_volume()`, initialization that forces a known volume state. Depends on `radio-isa.h` and `lm7000.h`.
- Integration/risk/study notes: only hardware-specific operations live here; the generic framework handles V4L2 plumbing. Risks are timing-sensitive analog volume changes and crude signal reporting (`!(inb() & 2)`).

## `sources/bpf-next/drivers/media/radio/radio-aztech.c`
- Purpose: ISA radio driver for Aztech cards, again layered over `radio-isa`.
- Important symbols/deps: `struct aztech`, board register bit definitions, LM7000 pin emitter `aztech_set_pins()`, stereo detect `aztech_g_rxsubchans()`, tune detect `aztech_g_signal()`, and 2-bit volume/mute mapping in `aztech_s_mute_volume()`.
- Integration/risk/study notes: minimal board logic; the framework supplies probing, controls, and node registration. Risk is low-resolution volume control (`max_volume = 3`) and hard dependence on two supported I/O ports.

## `sources/bpf-next/drivers/media/radio/radio-cadet.c`
- Purpose: standalone ISA V4L2 driver for ADS Cadet AM/FM/RDS hardware, not using the `radio-isa` helper because it implements richer behavior such as AM/FM bands and RDS reads.
- Important symbols/deps: `struct cadet`, dual-band `bands[]`, tuner shift-register read/write helpers (`cadet_gettune`, `cadet_settune`), RDS FIFO/timer machinery, custom file ops with `.read`/`.poll`, optional PnP probing plus manual unsafe probing fallback.
- Integration/risk/study notes: broader feature set than the generic ISA framework, including `V4L2_CAP_RDS_CAPTURE`; tuning picks AM/FM band from requested frequency. Risks are timer-driven FIFO polling, single global device instance, and nontrivial low-level bit-banging with magic register values.

## `sources/bpf-next/drivers/media/radio/radio-gemtek.c`
- Purpose: ISA driver for GemTek radio cards using a BU2614FS-like serial protocol, implemented via the `radio-isa` framework with optional auto-probing and optional “hard mute”.
- Important symbols/deps: `struct gemtek`, extensive BU2614 field macros and `gemtek_bu2614_set()`, transmission routine `gemtek_bu2614_transmit()`, frequency conversion `gemtek_convfreq()`, probe routine that validates bus response, `hardmute` module parameter.
- Integration/risk/study notes: this driver embeds a full custom PLL word builder instead of using `lm7000.h`. Risks are reverse-engineered protocol assumptions, many magic timing/bit-layout constants, and behavior changes under `hardmute` where muted state powers down the PLL.

## `sources/bpf-next/drivers/media/radio/radio-isa.c`
- Purpose: generic framework that provides V4L2 device/control/ioctl scaffolding for many ISA radio boards, leaving only hardware-specific ops to child drivers.
- Important symbols/deps: query/tuner/frequency/control handlers, `radio_isa_common_probe/remove()`, `radio_isa_probe/remove()`, optional PnP probe/remove, shared frequency range constants, and control clustering for mute+volume. Consumes `struct radio_isa_driver`/`radio_isa_ops` from `radio-isa.h`.
- Integration/risk/study notes: centralizes resource requests, V4L2 registration, standard controls, and initial tuning. Risks are framework-wide behavior choices such as fixed FM band limits, default stereo assumptions, and freeing `isa` on many failure paths, which child drivers must match.

## `sources/bpf-next/drivers/media/radio/radio-isa.h`
- Purpose: interface contract for ISA radio framework users.
- Important symbols: `struct radio_isa_card`, `struct radio_isa_ops`, `struct radio_isa_driver`, plus exported probe/match/remove helpers and optional PnP hooks.
- Integration/risk/study notes: board drivers plug in by filling ops and metadata, so this header defines the extension points and lifetime expectations. Study this before any ISA radio driver because nearly all board files are thin adapters around it.

## `sources/bpf-next/drivers/media/radio/radio-keene.c`
- Purpose: USB FM transmitter driver for the Keene device, presenting a V4L2 radio/modulator node and controlling transmit frequency, power, compression gain, stereo, mute, and preemphasis.
- Important symbols/deps: `struct keene_device`, HID-style control transfers `keene_cmd_main()` and `keene_cmd_set()`, modulator ioctls rather than tuner ioctls, controls `V4L2_CID_TUNE_POWER_LEVEL`, `V4L2_CID_TUNE_PREEMPHASIS`, `V4L2_CID_AUDIO_COMPRESSION_GAIN`, suspend/resume that replays configuration.
- Integration/risk/study notes: probe includes a product-string sanity check because the USB ID collides with another device. Risks: protocol is still magic-value driven, TX power conversion is a linear formula without visible validation beyond control bounds, and disconnect stores a `v4l2_device *` in interface data instead of the outer struct.

## `sources/bpf-next/drivers/media/radio/radio-ma901.c`
- Purpose: USB FM receiver driver for MasterKit MA901, handling frequency, volume, and mono/stereo mode, with comments noting missing telemetry and mute emulation.
- Important symbols/deps: `struct ma901radio_device`, vendor command numbers `MA901_RADIO_SET_*`, setters `ma901radio_set_freq()`, `ma901radio_set_volume()`, `ma901_set_stereo()`, tuner ioctls, one volume control, simple USB lifecycle.
- Integration/risk/study notes: the device appears to retain state on its own, so probe does little initialization; the driver relies on product/manufacturer string matching because the USB ID is generic. Risks are incomplete feature coverage (`muted` field unused in control path, TODOs for stats/mute), and optimistic suspend/resume no-ops.

## `sources/bpf-next/drivers/media/radio/radio-maxiradio.c`
- Purpose: PCI radio driver for the Guillemot Maxi Radio FM 2000, built around the shared `tea575x` tuner helper.
- Important symbols/deps: `struct maxiradio`, TEA5757 pin mappings, `maxiradio_tea575x_set_pins()/get_pins()`, `snd_tea575x_init()/exit()`, PCI probe/remove, single-instance naming via `atomic_t maxiradio_instance`.
- Integration/risk/study notes: this file is mostly a board-specific transport layer for the generic TEA575x core. Risks: hardware cannot read tuner data back except mono/stereo indication (`cannot_read_data = true`), and comments explicitly note a mute regression when changing frequency.
