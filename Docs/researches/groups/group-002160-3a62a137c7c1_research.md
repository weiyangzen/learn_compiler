## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-core.c`
- Purpose: main PCI/V4L2 driver core for CX23885/887/888 bridges. Owns probe/remove, reset/shutdown, IRQ dispatch, SRAM/DMA/RISC programming, TS port setup, GPIO helpers, and cross-subsystem registration.
- Important symbols/configuration: module params `dma_reset_workaround`, `debug`, `disable_analog_video[]`, `card[]`; SRAM layouts `cx23885_sram_channels[]` vs `cx23887_sram_channels[]`; IRQ mask helpers `cx23885_irq_*`; DMA/RISC builders `cx23885_risc_*`; lifecycle `cx23885_initdev`, `cx23885_dev_setup`, `cx23885_reset`, `cx23885_finidev`.
- Dependencies: Linux PCI/DMA/interrupt APIs, videobuf2, V4L2 core/subdevs, board tables from `cx23885-cards.c`, I2C/IR/video/DVB/audio/encoder helper modules, CI helpers (`cimax2`, `altera-ci`).
- Integration role: central coordinator. Detects board/bridge, maps MMIO, configures three I2C buses, initializes analog/DVB/encoder ports, installs shared IRQ handler, and routes interrupt work to video/audio/IR/DVB/CI paths.
- Risks: many board-specific branches and magic register values; DMA reset workaround is platform heuristic based on host IOMMU PCI IDs; RISC/SRAM programming uses `BUG()`/`BUG_ON()` on unexpected states; partial init failures rely on multi-stage cleanup; buffer wakeup logic depends on 16-bit hardware counters and queue discipline.
- Study notes: track the control flow `probe -> dev_setup -> reset -> submodule register`; understand TS buffer chaining in `cx23885_buf_queue`; compare `cx23885_start_dma`/`cx23885_stop_dma`; inspect how `need_dma_reset` gates `cx23885_clear_bridge_error`.

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-dvb.c`
- Purpose: DVB transport/video-buffer integration plus frontend/tuner/CI attachment for many board variants.
- Important symbols/configuration: VB2 DVB ops `dvb_qops`; `alt_tuner` module param; many static demod/tuner config structs; board attachment switch in `dvb_register`; CI/MAC setup in `dvb_register_ci_mac`; exported entrypoints `cx23885_dvb_register` / `_unregister`.
- Dependencies: videobuf2-dvb, dozens of demod/tuner drivers via `dvb_attach` or dynamic I2C client creation, CI modules (`sp2`, `altera-ci`, NetUP helpers), EEPROM reads via `tveeprom_read`.
- Integration role: binds each TS port from core to concrete frontend hardware, configures DMA queueing for MPEG TS capture, exposes DVB adapter(s), and optionally attaches CI controllers and per-port MAC addresses.
- Risks: very large board switch with repetitive patterns and fragile per-board assumptions; dynamic module/I2C-client lifecycle is complex and easy to leak or mismatch; some ports share buses/frontends (`mfe_shared`), so gate control correctness matters; many paths fall through to generic detach/`-EINVAL`, making error provenance hard to trace.
- Study notes: separate “old style `dvb_attach` frontend” paths from “new I2C client instantiated demod/tuner” paths; watch how `port->i2c_client_*` ownership is recorded for teardown; `cx23885_set_frontend_hook` and custom `set_voltage` wrappers are common board customizations.

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-f300.c`
- Purpose: bit-banged GPIO protocol to a Silicon Labs C8051F300 microcontroller used for LNB power/voltage control on specific satellite boards.
- Important symbols/configuration: GPIO mapping `F300_DATA/RESET/CLK/BUSY`; low-level helpers `f300_set_line`, `f300_get_line`, `f300_send_byte`, `f300_get_byte`; protocol transaction `f300_xfer`; exported `f300_set_voltage`.
- Dependencies: core GPIO helpers from `cx23885-core.c`, DVB frontend SEC voltage enum.
- Integration role: plugged into frontend `set_voltage` callbacks for boards like TeVii S470/TBS 6920.
- Risks: timing-sensitive `udelay/msleep` bit-banging, no locking around GPIO use, fixed-size protocol buffer with manual checksum, timeout/error reporting is minimal.
- Study notes: voltage control is encoded as a short write-port command packet; the device uses busy polling on `GPIO3` before a readback/ack phase.

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-f300.h`
- Purpose: tiny public header exposing the F300 voltage-control hook.
- Important symbols/configuration: `f300_set_voltage(struct dvb_frontend *, enum fe_sec_voltage)`.
- Dependencies: relies on DVB frontend types from includers.
- Integration role: lets DVB board-attach code wire the F300 microcontroller into SEC voltage handling.
- Risks: no include guard or direct type includes here, so callers must already have the right DVB declarations in scope.
- Study notes: purely an interface file; implementation details live entirely in `cx23885-f300.c`.

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-i2c.c`
- Purpose: raw I2C master implementation for the bridge’s three hardware I2C engines, plus optional bus scan and AV-core clock toggling helper.
- Important symbols/configuration: module params `i2c_debug`, `i2c_scan`; bus control bits `I2C_EXTEND`, `I2C_NOSTOP`; transfer helpers `i2c_sendbytes`, `i2c_readbytes`, `i2c_xfer`; registration `cx23885_i2c_register`; `cx23885_av_clk`.
- Dependencies: Linux I2C core, MMIO accessors from `cx23885.h`, V4L2 device pointer storage, optional IR subdevice probing via `i2c_new_scanned_device`.
- Integration role: provides the bus abstraction used by analog tuners, DVB frontends, EEPROM/CI chips, IR receiver probing, and AV-core clock control.
- Risks: uses polling with fixed retry/delay rather than interrupts; `cx23885_i2c_register` checks `bus->i2c_rc` but does not visibly assign it from `i2c_add_adapter`, so success/failure handling looks suspicious in the visible code; debug printing interleaves `printk`/`pr_cont`.
- Study notes: combined write-then-read transactions are explicitly optimized when consecutive messages share the same address; bus 3 is the internal fast bus (`1.95 MHz`) used for AV-core internals.

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-input.c`
- Purpose: rc-core integration for infrared receive, using a V4L2 IR subdevice as the hardware backend.
- Important symbols/configuration: event ingestion `cx23885_input_process_measurements`; worker-facing handler `cx23885_input_rx_work_handler`; lifecycle `cx23885_input_init`, `_fini`, `_ir_start`, `_ir_stop`; per-board protocol setup in `_ir_start`.
- Dependencies: rc-core, V4L2 subdev IR API, workqueues scheduled by `cx23885-ir.c`.
- Integration role: converts raw IR events from the subdevice into rc-core raw events, registers a Linux remote-control input device, and selects keymaps/protocol assumptions per supported board.
- Risks: board support is explicit and conservative, so unsupported-but-similar boards are ignored; overrun recovery toggles subdevice state and depends on `ir_input_stopping` to avoid races; different boards use different timing/filter assumptions that are hardcoded.
- Study notes: there are two major RX parameter profiles visible: Hauppauge/DVBSky-style pulse-width baseband and NEC-style pulse-width with carrier constraints; `cx23885_input_fini` always shuts hardware down before unregistering rc-core state.

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-input.h`
- Purpose: header for IR input-facing entrypoints.
- Important symbols/configuration: `cx23885_input_rx_work_handler`, `cx23885_input_init`, `cx23885_input_fini`.
- Dependencies: requires `struct cx23885_dev` and `u32` from includers.
- Integration role: links core/IR worker code with rc-core integration code.
- Risks: minimal; just declarations.
- Study notes: RX work handler is distinct from the lower-level V4L2 notification handler in `cx23885-ir.c`.

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-ioctl.c`
- Purpose: advanced debug ioctl support for chip/register inspection and modification.
- Important symbols/configuration: `cx23885_g_chip_info`; under `CONFIG_VIDEO_ADV_DEBUG`, `cx23885_g_register` / `cx23885_s_register` plus cx23417-specific helpers.
- Dependencies: V4L2 debug ioctl structs, PCI BAR size checks, encoder register accessors `mc417_register_read/write`.
- Integration role: exposes bridge MMIO and optional cx23417 encoder register access through V4L2 debug ioctls.
- Risks: guarded only by config, not privilege logic here; register access is restricted to aligned offsets/ranges but still writes live hardware state.
- Study notes: `match.addr == 0` means bridge MMIO, `== 1` means cx23417 encoder space.

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-ioctl.h`
- Purpose: declarations for shared ioctl helpers.
- Important symbols/configuration: always exports `cx23885_g_chip_info`; register get/set are only declared under `CONFIG_VIDEO_ADV_DEBUG`.
- Dependencies: callers must already include relevant V4L2/file types.
- Integration role: lets `cx23885-video.c` wire optional debug ioctls into its ioctl table.
- Risks: none beyond conditional API shape under config.
- Study notes: public surface intentionally mirrors what `video_ioctl_ops` conditionally exposes.

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-ir.c`
- Purpose: lower-level IR notification/workqueue glue between V4L2 subdevice callbacks and the rc-core-facing input layer.
- Important symbols/configuration: bit indices `CX23885_IR_*`; work handlers `cx23885_ir_rx_work_handler`, `cx23885_ir_tx_work_handler`; V4L2 notification entrypoints `cx23885_ir_rx_v4l2_dev_notify`, `_tx_v4l2_dev_notify`.
- Dependencies: workqueues, V4L2 device/subdevice API, `cx23885-input.c`.
- Integration role: accumulates IR event bits, schedules or directly runs work depending on whether the notifier came from the integrated AV core or an IRQ-context IR block, and forwards RX events to rc-core logic.
- Risks: TX path currently only clears/synthesizes events and does no further handling; notification bits are shared mutable state and correctness depends on bit operations plus work scheduling.
- Study notes: special-case fast path for `sd == dev->sd_cx25840` avoids rescheduling because that notifier already arrives from workqueue context.

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-ir.h`
- Purpose: IR helper declarations.
- Important symbols/configuration: notify callbacks and work handlers for RX/TX.
- Dependencies: V4L2 subdev and workqueue types must be visible to includers.
- Integration role: connects core notify setup with IR/input implementation units.
- Risks: none visible.
- Study notes: header intentionally separates generic IR plumbing from rc-core-facing input APIs.

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-reg.h`
- Purpose: register map and hardware bit definitions for the bridge, DMA engines, video/audio blocks, GPIO, I2C buses, and RISC instruction encoding.
- Important symbols/configuration: RISC opcodes/flags (`RISC_WRITE`, `RISC_JUMP`, etc.); PCI/VID/AUDIO interrupt masks/status regs; DMA pointer/count regs; GPIO/MC417 regs; I2C1/2/3 MMIO blocks.
- Dependencies: used by essentially every source file via `cx23885.h`.
- Integration role: the ABI contract between driver software and cx23885/cx23887/cx23888 hardware.
- Risks: many duplicated/superset mask definitions (`VID_B_MSK_*` appears twice, plus `VID_BC_MSK_*`); magic offsets dominate higher-level code, so incorrect constants would be catastrophic.
- Study notes: comments at top explain SRAM/CDT/CMDS concepts that are directly consumed by `cx23885_sram_channel_setup` and RISC DMA code.

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-vbi.c`
- Purpose: vertical blanking interval capture support on analog video port A.
- Important symbols/configuration: module params `vbibufs`, `vbi_debug`; format constants `VBI_LINE_LENGTH`, NTSC/PAL line counts; VBI format helper `cx23885_vbi_fmt`; IRQ handling `cx23885_vbi_irq`; VB2 ops `cx23885_vbi_qops`.
- Dependencies: videobuf2 DMA-SG, core RISC/VBI wakeup helpers, analog video IRQ path in `cx23885-video.c`.
- Integration role: supplies VBI-specific buffer sizing, RISC program construction, DMA start/stop, and wakeup processing for the shared analog capture device.
- Risks: `vbibufs` parameter is declared but not used in visible code; start/stop paths manipulate DMA and active list directly with minimal abstraction; relies on video IRQ path having already screened major error bits.
- Study notes: VBI buffer building uses `cx23885_risc_vbibuffer` with separate top/bottom offsets so closed-caption lines land in expected user-space positions.

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-video.c`
- Purpose: analog video/VBI V4L2 capture implementation, including format negotiation, input/audio routing, tuner controls, DMA buffer queueing, IRQ handling, and device registration.
- Important symbols/configuration: module params `video_nr[]`, `vbi_nr[]`, `video_debug`, `irq_debug`, `vid_limit`; pixel format table `formats[]`; queue ops `cx23885_video_qops`; ioctl table `video_ioctl_ops`; mux helpers `cx23885_video_mux`, `cx23885_audio_mux`, Flatiron audio helpers.
- Dependencies: V4L2 core/ioctl/subdev APIs, VB2 DMA-SG, core DMA/RISC helpers, VBI module, optional tuner subdevices, optional debug ioctl helpers, ALSA registration.
- Integration role: exposes `/dev/video*` and `/dev/vbi*`, drives the cx25840 AV core via subdev calls, configures analog tuner/audio routing, and handles analog DMA completion/error interrupts.
- Risks: substantial board-specific exceptions for tuner capabilities and audio routing; `vid_limit` is declared but not used in visible code; field-order logic in `buffer_prepare` is subtle and board-dependent (`force_bff` workaround); analog and hybrid board behavior diverges heavily.
- Study notes: follow `cx23885_video_register` for registration order; `cx23885_set_freq_via_ops` shows hybrid boards reusing DVB tuner ops for analog tuning; Flatiron access occurs over internal I2C bus 3 and only for some audio-input cases.

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885-video.h`
- Purpose: tiny header for Flatiron audio helper accessors.
- Important symbols/configuration: `cx23885_flatiron_write`, `cx23885_flatiron_read`.
- Dependencies: requires `struct cx23885_dev`, `u8`.
- Integration role: makes Flatiron control available to other driver units if needed.
- Risks: none visible.
- Study notes: implementation is in `cx23885-video.c`; no broader video APIs are declared here.

## `sources/bpf-next/drivers/media/pci/cx23885/cx23885.h`
- Purpose: primary shared driver header defining board IDs, device state, DMA/buffer structs, TS port abstraction, GPIO constants, helper macros, and exported cross-file APIs.
- Important symbols/configuration: board enum list; `struct cx23885_dev`, `struct cx23885_tsport`, `struct cx23885_buffer`, `struct sram_channel`; MMIO macros `cx_read/cx_write/cx_set/cx_clear`; port/board descriptors and numerous extern declarations.
- Dependencies: Linux PCI/I2C/mutex/slab plus V4L2, VB2, DVB, rc-core, tuner, EEPROM headers; includes `cx23885-reg.h`.
- Integration role: the internal contract that binds all cx23885 source files together; it encodes the driver’s object model and key cross-module entrypoints.
- Risks: very large header with many unrelated responsibilities; `INPUT(nr)` macro depends on a local `dev` identifier existing in scope; several board-specific behaviors are expressed only as raw constants/flags, increasing coupling.
- Study notes: understanding `struct cx23885_dev` is essential; it shows how analog, DVB, encoder, IR, audio, and I2C subsystems coexist on one PCI function.
