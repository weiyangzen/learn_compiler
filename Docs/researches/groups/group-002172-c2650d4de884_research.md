## `sources/bpf-next/drivers/media/pci/saa7134/saa7134-core.c`
- Purpose: main PCI/V4L2 driver core for SAA7130/34 boards; owns probe/remove, MMIO/IRQ setup, DMA queue lifecycles, suspend/resume, and submodule attachment.
- Important symbols/config: module params for debug, ALSA enable, latency, `saa7134_userptr`, per-device node numbers, `saa7134_devlist`/`mops_list`, exported DMA sound hooks, async `request_submodules()`, DMA pagetable helpers, and `saa7134_set_dmabits()` which maps active capture paths onto chip DMA/task/IRQ bits.
- Dependencies: PCI, DMA API, V4L2/vb2, media controller, workqueues/timers, board tables and many sibling units (`video`, `vbi`, `ts`, `input`, `tvaudio`, `i2c`); MPEG backends plug in through `struct saa7134_mpeg_ops`.
- Integration role: `saa7134_initdev()` creates the device, initializes hardware in two phases, registers I2C/subdevs/video nodes, optionally media entities, then attaches matching MPEG backend from `mops_list`; IRQ handler fans out to video/VBI/TS/IR paths and preserves RA3 interrupts for the ALSA sidecar.
- Risks: probe/remove error paths are complex; `saa7134_pgtable_build()` and buffer/page helpers trust callers not to exceed the 4 MB DMA address space; async module loading means media topology can change after registration; resume explicitly disables DMA audio with a `FIXME`.
- Study notes: follow `probe -> hwinit1 -> i2c_register -> hwinit2 -> video register`, then `irq -> *_done -> saa7134_buffer_finish/next`; `need_two` queues and field-split setup are the key abstractions for DMA scheduling.

## `sources/bpf-next/drivers/media/pci/saa7134/saa7134-dvb.c`
- Purpose: board-specific DVB/ATSC/SAT frontend glue for the TS engine; mostly attachment/configuration of demods, tuners, LNB power chips, and firmware callbacks.
- Important symbols/config: global `antenna_pwr`, `use_frontend`, many static config structs (`mt352_config`, `tda1004x_config`, `tda18271_config`, etc.), helper wrappers for tuner init/sleep/gate control, and `dvb_init()`/`dvb_fini()` as the backend entry points.
- Dependencies: `vb2_dvb`, `saa7134_ts_qops`, the core I2C adapter, many external frontend/tuner drivers, firmware loading via `request_firmware`, and board-specific GPIO helpers like `saa7134_set_gpio()`.
- Integration role: registers as `SAA7134_MPEG_DVB` through `saa7134_ts_register()`; when core detects a board whose `mpeg` type matches, `dvb_init()` allocates one frontend, initializes the TS vb2 queue, runs a large board switch to attach the right frontend chain, then registers the DVB bus.
- Risks: the giant board switch is fragile and policy-heavy; hybrid boards depend on `use_frontend` global state; several paths override frontend ops (`sleep`, `set_voltage`, `i2c_gate_ctrl`) and stash originals in `dev`, so ordering matters; attach failures often collapse to generic `-EINVAL`.
- Study notes: read `configure_tda827x_fe()` once, then skim `dvb_init()` by board family: MT352/TDA1004x terrestrial, TDA10086 satellite, NXT200x/LGDT/S5H/MB86A ATSC/ISDB-like variants; `attach_xc3028` is a late tuner-attach special case.

## `sources/bpf-next/drivers/media/pci/saa7134/saa7134-empress.c`
- Purpose: exposes an MPEG capture node for boards with an onboard encoder (“empress”), reusing the transport-stream DMA path.
- Important symbols/config: `empress_nr[]`, `start_streaming()`/`stop_streaming()`, MPEG-only format ops (`VIDIOC_*FMT*` returning `V4L2_PIX_FMT_MPEG`), `empress_ctrl_filter()`, and `empress_init()`/`empress_fini()`.
- Dependencies: vb2 TS helpers from `saa7134-ts.c`, V4L2 control/event APIs, pad-format calls to the encoder subdevice (`saa_call_all(dev, pad, get/set_fmt, ...)`), and the common tuner/input ioctls from the analog side.
- Integration role: registers as `SAA7134_MPEG_EMPRESS`; `empress_init()` allocates a dedicated `video_device`, builds a vb2 queue whose `drv_priv` points at `dev->ts_q`, merges selected controls from the analog device and encoder subdev, and registers a capture node.
- Risks: `VB2_USERPTR` is intentionally unsupported because the DMA engine needs page-aligned starts; `stop_streaming()` toggles `SPECIAL_MODE` as a reset sequence and may affect broader chip state; signal-change work currently only logs.
- Study notes: the data plane is TS, not raw video; format negotiation is mostly a proxy to the encoder subdevice, with size forced to `TS_PACKET_SIZE * dev->ts.nr_packets`.

## `sources/bpf-next/drivers/media/pci/saa7134/saa7134-go7007.c`
- Purpose: bridges an external GO7007 encoder to the SAA7134 using GPIO-based HPI commands plus TS DMA for compressed output.
- Important symbols/config: HPI address/command enums, `struct saa7134_go7007`, GPIO read/write primitives, `saa7134_go7007_hpi_ops`, TS IRQ handler `saa7134_go7007_irq_ts_done()`, and init/fini backend hooks.
- Dependencies: GO7007 core (`go7007_alloc`, `go7007_boot_encoder`, `go7007_parse_video_stream`), V4L2 subdev, DMA page mapping, SAA7134 TS registers/channel 5, and `dev->empress_dev` as the handle to the GO7007 V4L2 node.
- Integration role: registers as `SAA7134_MPEG_GO7007`; core attaches it via `mops`, and TS IRQ completion is delegated to `irq_ts_done` so compressed pages are parsed and re-armed in ping-pong buffers.
- Risks: low-level HPI paths use busy-wait/poll loops and return plain `-1` in several places; cleanup is manual and sensitive to partial init; fixed one-page top/bottom DMA buffers limit elasticity and assume the parser can keep up.
- Study notes: follow `interface_reset -> send_firmware -> stream_start`; the SAA7134 is acting as a transport bridge, not as the encoder itself.

## `sources/bpf-next/drivers/media/pci/saa7134/saa7134-i2c.c`
- Purpose: implements the chip’s internal I2C master and uses it for EEPROM probing, tuner/demod access, and optional bus scanning.
- Important symbols/config: `i2c_debug`, `i2c_scan`, status/attribute enums, `i2c_get_status/reset/send/recv`, `saa7134_i2c_xfer()`, MD7134 EEPROM gate workaround, and `saa7134_i2c_register()/unregister()`.
- Dependencies: Linux I2C core, SAA7134 I2C MMIO registers, EEPROM/I2C IR devices, and the V4L2 device stored as adapter data for subdevice discovery.
- Integration role: core calls `saa7134_i2c_register()` after IRQ setup; that adds the adapter, reads the board EEPROM into `dev->eedata`, optionally scans the bus, then probes any I2C IR receiver.
- Risks: transfer logic carries silicon-specific quirks, including an extra read workaround and a fake repeated-start workaround for some demods; `i2c_add_adapter()` return value is ignored here; scanning/probing can perturb fragile devices.
- Study notes: the implementation mixes controller status polling with synthesized `START/CONTINUE/STOP` commands; `functionality()` advertises only `I2C_FUNC_SMBUS_EMUL`, so callers should not assume a full-featured master.

## `sources/bpf-next/drivers/media/pci/saa7134/saa7134-input.c`
- Purpose: infrared remote support for both GPIO-based and I2C-based remotes, wired into rc-core and the main IRQ path.
- Important symbols/config: module params `disable_ir`, `ir_debug`, `pinnacle_remote`; GPIO decoder `build_key()`, many board-specific `get_key_*` helpers, `saa7134_ir_open/close`, `saa7134_input_init1()`, and `saa7134_probe_i2c_ir()`.
- Dependencies: rc-core, timer/IRQ infrastructure, SAA7134 GPIO registers, the I2C adapter for external IR microcontrollers, and board tables for remote type and keymap selection.
- Integration role: GPIO remotes are configured in `saa7134_input_init1()` during core init; I2C remotes are probed after bus registration; runtime delivery enters through `saa7134_input_irq()` from the core IRQ handler or timer polling.
- Risks: behavior is highly board-specific and timing-sensitive; some remotes use polling, some edge IRQs, some raw IR edge capture; several paths rely on GPIO side effects during open/resume to receive key-up events.
- Study notes: separate the three modes mentally: GPIO scancode extraction, raw edge capture (`raw_decode`), and I2C helper remotes; the board switch in `saa7134_input_init1()` is the policy center.

## `sources/bpf-next/drivers/media/pci/saa7134/saa7134-reg.h`
- Purpose: shared hardware register map and bit definitions for SAA7130/33/34/35 chips.
- Important symbols/config: PCI device IDs; DMA register families `SAA7134_RS_*`; `MAIN_CTRL`, `IRQ1/IRQ2/IRQ_REPORT`, decoder/scaler/audio/I2C/TS/GPIO register offsets, and many bit masks used across the driver family.
- Dependencies: included by every implementation file here; macros encode both 32-bit register indices (`>> 2`) and raw 8-bit offsets depending on access pattern.
- Integration role: this header is the hardware ABI for the driver; channel numbering and interrupt meanings here explain why RA2 is TS, RA3 is audio DMA, and task A/B registers are shared across video/VBI setup.
- Risks: mixing byte-address and dword-index macros is easy to misuse; typo-preserved legacy names like `SAA7134_THRESHOULD` are part of the existing interface and should not be “cleaned up” casually.
- Study notes: when tracing code, first identify whether a call uses `saa_writeb/readb` or `saa_writel/readl`; that tells you whether the macro should already be shifted.

## `sources/bpf-next/drivers/media/pci/saa7134/saa7134-ts.c`
- Purpose: common transport-stream DMA support and vb2 queue operations shared by DVB and MPEG-encoder backends.
- Important symbols/config: `ts_debug`, `buffer_activate()`, exported `saa7134_ts_*` queue helpers, `saa7134_ts_init_hw/start/stop`, module params `tsbufs` and `ts_nr_packets`, and `saa7134_irq_ts_done()`.
- Dependencies: vb2 SG DMA, core pagetable/buffer helpers, board TS metadata (`ts_type`, `ts_force_val`), DMA channel 5, and the core timeout/reset path.
- Integration role: `dvb.c` and `empress.c` reuse `saa7134_ts_qops` or the lower-level helpers; `dev->ts_q` is the shared DMA queue object, and IRQ completion from the core advances it field-by-field.
- Risks: planar video capture and TS share DMA resources, so `start_streaming()` rejects TS when planar video is busy; queue init allocates pagetables without visible error handling here; field/RA2 status interpretation is hardware-specific and easy to break.
- Study notes: `buffer_activate()` sets alternating BA1/BA2 addresses based on `dev->ts_field`; `saa7134_ts_start()` is the hardware programming point, while vb2 helpers mostly validate sizes and build pagetables.

## `sources/bpf-next/drivers/media/pci/saa7134/saa7134-tvaudio.c`
- Purpose: analog TV-audio control, carrier scanning, stereo/lang selection, mute routing, and I2S enablement for encoder-equipped boards.
- Important symbols/config: debug/clock module params, `mainscan[]` and `tvaudio[]` carrier tables, `tvaudio_setmode()`, `tvaudio_thread()` for SAA7134, DSP helpers plus `tvaudio_thread_ddep()` for SAA7133/7135, and public helpers like `saa7134_tvaudio_setmute()` and `saa7134_enable_i2s()`.
- Dependencies: audio/MMIO registers, kthreads with freezer support, board audio clock data, current input/tvnorm/tuner state, and empress/go7007 I2S consumers.
- Integration role: core late-init starts the appropriate audio thread, resume replays audio setup, and input changes call back into `saa7134_tvaudio_setinput()`/`do_scan()` to rescan carriers or retarget muxes.
- Risks: carrier detection is heuristic and sleep-heavy; global module params affect all devices; some error paths only log failures (`kernel_thread() failed`, DSP wait timeouts) without strong recovery.
- Study notes: there are effectively two implementations: direct register control for SAA7134 and DSP-routed control for SAA7133/7135; the mute path also drives external GPIO muxes, so audio and board-routing logic are coupled.

## `sources/bpf-next/drivers/media/pci/saa7134/saa7134-vbi.c`
- Purpose: programs VBI task A/B capture and provides vb2 queue operations for VBI DMA.
- Important symbols/config: `VBI_LINE_COUNT`, `VBI_LINE_LENGTH`, `task_init()`, VBI-specific `buffer_activate()/buffer_prepare()/queue_setup()`, exported `saa7134_vbi_qops`, and `saa7134_irq_vbi_done()`.
- Dependencies: current `tvnorm` geometry, core pagetable/buffer helpers, vb2 DMA SG, scaler/VBI registers, and the shared timeout/IRQ infrastructure from the core.
- Integration role: core initializes `dev->vbi_q`, registers a VBI device node, and dispatches RA0 VBI interrupts here; buffers are finished only after both fields have been observed.
- Risks: `buffer_prepare()` rejects non-page-aligned SG offsets; visible line count is clamped to 17 and line length is fixed at 2048, so hardware or format variation is intentionally constrained; field tracking depends on reliable status bits.
- Study notes: this path is simpler than video capture because it always programs both task A and B for VBI and maps DMA channels 2 and 3 to the same pagetable-backed buffer halves.
