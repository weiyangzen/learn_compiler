## `sources/bpf-next/drivers/media/pci/bt8xx/bttv-driver.c`
- Purpose: primary PCI/V4L2 driver for Bt848/849/878/879 capture cards. It owns module parameters, device probe/remove, video/radio/VBI device registration, control handling, streaming state, IRQ dispatch, input/audio routing, TV norm selection, and crop/resource arbitration.
- Important symbols/config: `BTTV_VERSION`; global device registry `bttv_num`/`bttvs[]`; many `module_param*` tunables for buffer sizing, endian mode, GPIO/debug, crop reset, analog filtering, automute, and per-device node numbers. `bttv_tvnorms[]` defines per-standard timing/crop/VBI geometry, and `formats[]` maps V4L2 pixel formats to BT848 hardware encodings.
- Core integration points: uses `bttvp.h` internals, V4L2/vb2 APIs, board tables `bttv_tvcards[]`, subdevice calls via `bttv_call_all`, RISC/DMA helpers from `bttv-risc.c`, VBI helpers from `bttv-vbi.c`, GPIO/I2C/input setup from sibling files, and async DVB autoload through `request_module("dvb-bt8xx")`.
- Dataflow: userspace configures format/input/std/crop through `bttv_ioctl_ops`; `buf_prepare` builds per-buffer RISC programs; `start_streaming` claims `RESOURCE_*`; IRQ path advances active buffers with `bttv_irq_switch_video`/`_vbi`; `bttv_probe` initializes MMIO, IRQs, controls, card-specific hooks, I2C, tuner, radio, video nodes, and IR.
- Risks: heavy cross-coupling between crop/VBI/video resource tracking (`check_alloc_btres_lock`, `free_btres_lock`), interrupt-time list/DMA mutation under `s_lock`, many board-specific conditionals, and legacy compatibility behavior that intentionally preserves odd semantics. `set_pll`/timing tables and input switching are hardware-sensitive; wrong ordering can break sync or DMA.
- Study notes: follow `set_input` -> `video_mux`/`audio_input`/`set_tvnorm`; then `bttv_buffer_risc` in `bttv-risc.c`; then IRQ wakeup paths. The custom V4L2 private controls are direct register shims for analog decoder behavior.

## `sources/bpf-next/drivers/media/pci/bt8xx/bttv-gpio.c`
- Purpose: implements the newer internal “bttv-sub” bus plus synchronized GPIO accessors for bttv-based subdrivers.
- Important symbols/config: `bttv_sub_bus_type`; subdevice lifecycle helpers `bttv_sub_add_device`, `bttv_sub_del_devices`, `bttv_sub_register`, `bttv_sub_unregister`; GPIO helpers `bttv_gpio_inout`, `bttv_gpio_read`, `bttv_gpio_write`, `bttv_gpio_bits`.
- Dependencies: relies on `bttvp.h` for `struct bttv`, MMIO helpers `btread`/`btwrite`, and `gpio_lock`.
- Integration role: lets sibling/child drivers bind by name prefix on a private bus, and provides the lock-protected backend used by driver core, IR, and legacy GPIO API wrappers.
- Risks: driver matching is prefix-based (`strncmp(dev_name, wanted, len)`), so ambiguous names could bind unexpectedly. `bttv_gpio_write` is not lock-protected, unlike mask-based helpers, so callers must avoid racing raw writes with bitfield updates.
- Study notes: this is the preferred GPIO interface; `bttv-if.c` is explicitly legacy.

## `sources/bpf-next/drivers/media/pci/bt8xx/bttv-i2c.c`
- Purpose: implements both software bit-banged I2C and bt878 hardware-assisted I2C transport, plus convenience helpers for probing EEPROM/tuner/audio chips.
- Important symbols/config: module params `i2c_debug`, `i2c_hw`, `i2c_scan`, `i2c_udelay`; bit-bang hooks `bttv_bit_setscl/setsda/getscl/getsda`; hardware transfer path `bttv_i2c_xfer`; public helpers `bttv_I2CRead`, `bttv_I2CWrite`, `bttv_readee`, `init_bttv_i2c`, `fini_bttv_i2c`.
- Dependencies: Linux I2C core, `wait_event_interruptible_timeout` on `btv->i2c_queue`, IRQ-delivered `BT848_INT_I2CDONE`, and `tveeprom_read`.
- Integration role: probe path calls `init_bttv_i2c`; the main IRQ handler signals `i2c_done`; card/tuner/audio/IR subdevices hang off `btv->c.i2c_adap`.
- Risks: hardware I2C completion depends on interrupt delivery and shared state `btv->i2c_done`; timeout/error handling collapses to `-EIO`, so diagnosis is coarse. The bus scan issues zero-length receives, which is probe-style legacy behavior and hardware-specific.
- Study notes: distinguish bt848 software I2C from bt878 hardware I2C. `btv->i2c_rc` gates most higher-level probe helpers, so failed adapter init effectively disables dependent features.

## `sources/bpf-next/drivers/media/pci/bt8xx/bttv-if.c`
- Purpose: legacy exported GPIO interface for external kernel modules.
- Important symbols/config: exported symbols `bttv_get_pcidev`, `bttv_gpio_enable`, `bttv_read_gpio`, `bttv_write_gpio`; uses global `bttv_num`/`bttvs[]`.
- Dependencies: wraps the newer GPIO helpers/macros from `bttvp.h`.
- Integration role: compatibility shim for older out-of-tree or older in-tree helpers that expect card-indexed GPIO access instead of the sub-bus API.
- Risks: card indexing is global and mutable across probe/remove; callers can hit `-ENODEV` during teardown. Interface is intentionally marked obsolete and lacks richer synchronization/context tracking.
- Study notes: when reading current behavior, prefer tracing the underlying `gpio_inout`, `gpio_read`, and `gpio_bits` implementations in `bttv-gpio.c`.

## `sources/bpf-next/drivers/media/pci/bt8xx/bttv-input.c`
- Purpose: GPIO- and I2C-based infrared remote support for selected bttv boards, including polling remotes and one legacy RC5-over-GPIO decoder.
- Important symbols/config: module params `ir_debug`, `ir_rc5_remote_gap`; main entry points `bttv_input_init`, `bttv_input_fini`, `bttv_input_irq`, `init_bttv_i2c_ir`; state struct `bttv_ir` is defined in `bttvp.h`.
- Dependencies: rc-core, board IDs from `bttv.h`, GPIO helpers from `bttv-gpio.c`, I2C IR helper type `IR_i2c_init_data`, and kernel timers.
- Integration role: probe optionally creates I2C IR client devices, then initializes a GPIO remote decoder if `has_remote`; main IRQ handler delegates GPINT to `bttv_input_irq`.
- Risks: board-specific bit masks and keyup/keydown semantics are fragile and hand-coded. RC5 decoder timing is heuristic (`ir_rc5_remote_gap`, timer-based end detection), so jitter or board differences can misdecode. Polling mode trades CPU for simplicity.
- Study notes: there are two separate paths: GPIO raw key extraction (`ir_handle_key`/`ir_enltv_handle_key`) and RC5 pulse decoding (`bttv_rc5_irq`/`bttv_rc5_timer_end`). I2C IR support is mostly device instantiation, not decoding logic here.

## `sources/bpf-next/drivers/media/pci/bt8xx/bttv-risc.c`
- Purpose: builds BT848/BT878 RISC DMA programs, computes capture geometry, installs per-field/VBI jump hooks into the main DMA loop, and starts/stops DMA.
- Important symbols/config: `bttv_risc_packed`, `bttv_risc_planar`, `bttv_calc_geo`, `bttv_apply_geo`, `bttv_risc_init_main`, `bttv_risc_hook`, `bttv_buffer_risc`, `bttv_buffer_risc_vbi`, `bttv_buffer_activate_video`, `bttv_buffer_activate_vbi`, `bttv_set_dma`. `VCR_HACK_LINES` suppresses last lines when the VCR hack option is enabled.
- Dependencies: scatter-gather DMA from vb2-dma-sg, `btcx_riscmem_*`, TV norm/crop state from `bttv-driver.c`, and BT848 register layout.
- Integration role: `buf_prepare` in video/VBI queues calls the RISC builders; IRQ-side switch functions swap active hook targets and wake completed buffers; geometry programming writes the actual capture registers.
- Risks: this file encodes low-level hardware ABI. Off-by-one errors in `offset`, `padding`, field layout, or jump patching will corrupt DMA or reorder fields. The geometry path keeps old behavior for default crops, so there are two scaling models to understand.
- Study notes: start with `bttv_risc_init_main` to understand slot layout, then `bttv_buffer_activate_video`/`_vbi`, then one of the builders. `bttv_calc_geo_old` exists for historical compatibility, not just optimization.

## `sources/bpf-next/drivers/media/pci/bt8xx/bttv-vbi.c`
- Purpose: VBI capture queue implementation and VBI format negotiation/reset logic.
- Important symbols/config: module params `vbibufs`, `vbi_debug`; vb2 ops `bttv_vbi_qops`; format helpers `bttv_try_fmt_vbi_cap`, `bttv_s_fmt_vbi_cap`, `bttv_g_fmt_vbi_cap`, `bttv_vbi_fmt_reset`; `VBI_OFFSET`, `VBI_BPL`, `VBI_DEFLINES`.
- Dependencies: V4L2 VBI API, resource/crop tracking in `struct bttv`, and VBI RISC builder `bttv_buffer_risc_vbi`.
- Integration role: the main driver wires these ops into the VBI video node, and uses `btv->vbi_fmt.end` / `crop_start` to prevent video/VBI scanline overlap.
- Risks: compatibility behavior intentionally pretends video/VBI windows may overlap even though hardware aborts VBI at video start. That means negotiated formats can overpromise captured lines. Resource interaction with crop is subtle and central.
- Study notes: the key invariant is encoded in `try_fmt`: VBI must start before video capture, but public API behavior preserves older looser semantics. Read alongside `check_alloc_btres_lock` and `disclaim_*_lines`.

## `sources/bpf-next/drivers/media/pci/bt8xx/bttv.h`
- Purpose: public bttv interface/header for other modules: board IDs, card table shape, legacy and new GPIO APIs, I2C helper declarations, and sub-bus types.
- Important symbols/config: long list of `BTTV_BOARD_*` identifiers; `struct bttv_core`; `struct tvcard`; `MUXSEL(...)` macro family for compile-time mux packing; subdevice and GPIO API declarations.
- Dependencies: V4L2, I2C, tuner, Linux device model.
- Integration role: stable-ish ABI surface for sibling drivers and external consumers. It exposes enough to identify cards, register subdrivers, and perform GPIO/I2C-adjacent operations without including the private `bttvp.h`.
- Risks: the board ID list is effectively ABI and sprawling; mistakes in `MUXSEL` use are compile-time silent bit packing errors. Some interfaces are explicitly obsolete but still exported.
- Study notes: `struct tvcard` explains most board-specific hooks used by `bttv-driver.c`; `bttv_core` is the shared object passed into subdevices.

## `sources/bpf-next/drivers/media/pci/bt8xx/bttvp.h`
- Purpose: private internal header tying the whole bttv subsystem together.
- Important symbols/config: format/resource constants, `struct bttv_tvnorm`, `struct bttv_format`, `struct bttv_ir`, `struct bttv_geometry`, `struct bttv_buffer`, `struct bttv_vbi_fmt`, `struct bttv_crop`, `struct bttv`, MMIO helper macros `btwrite`/`btread`/`btand`/`btor`/`btaor`.
- Dependencies: pulls in most kernel/media headers plus `bt848.h`, `btcx-risc.h`, and public `bttv.h`.
- Integration role: shared state contract among all bttv implementation files. Queue state, IRQ state, crop/VBI arbitration state, subdevice pointers, DMA memory, IR, and controls all live here.
- Risks: `struct bttv` is very large and has mixed locking domains (`lock`, `s_lock`, `gpio_lock`) documented only by comments. Misunderstanding which fields are protected by which lock is a likely maintenance hazard.
- Study notes: this header is the roadmap. The comments around `crop`, `vbi_end`, `crop_start`, and RISC state are especially useful before reading queue/IRQ code.

## `sources/bpf-next/drivers/media/pci/bt8xx/dst.c`
- Purpose: DVB frontend/card driver for TwinHan DST satellite/terrestrial/cable/ATSC hardware attached through the bt878 bridge.
- Important symbols/config: module params `verbose`, `dst_addons`, `dst_algo`; state machine helpers `dst_comm_init`, `write_dst`, `read_dst`, `dst_command`; capability/type tables `tuner_list[]` and `dst_tlist[]`; frontend ops tables for DVB-S/T/C/ATSC.
- Dependencies: DVB frontend core, bt878 GPIO control API (`bt878_device_control`), I2C transport, `dst_common.h` types/flags, and optional CA attachment.
- Integration role: probes the card microcontroller protocol, identifies firmware/device type, configures TS packet size, exposes `dvb_frontend_ops`, and translates frontend properties into 8/10-byte command packets (`tx_tuna`).
- Risks: protocol handling is largely opaque and table-driven; checksum, ACK, and readiness sequencing must be exact. There is substantial firmware/version branching, magic constants in packet bytes, and limited validation of returned buffers. Error recovery repeatedly toggles GPIO/PIO/reset lines and can mask root causes.
- Study notes: read in this order: low-level GPIO/PIO helpers, `dst_get_device_id`/type tables, `dst_command`, then tuning helpers like `dst_set_freq`, `dst_set_symbolrate`, and `dst_write_tuna`. `dst_type_flags` are the behavioral switchboard.

## `sources/bpf-next/drivers/media/pci/bt8xx/dst_ca.c`
- Purpose: Common Interface / CA userspace control path for DST hardware, exposing a DVB CA device and translating EN50221-style messages to DST-specific command packets.
- Important symbols/config: local verbosity levels; `dst_ci_command`, `dst_put_ci`, `ca_get_app_info`, `ca_get_ca_info`, `ca_get_slot_caps`, `ca_get_slot_info`, `ca_send_message`, `dst_ca_ioctl`, `dst_ca_attach`.
- Dependencies: DVB CA UAPI, `dst_common.h` transport/reset helpers, usercopy, and the same `dst_mutex` used by frontend protocol code.
- Integration role: optional companion device attached from DST frontend state; provides `CA_SEND_MSG`, `CA_GET_MSG`, slot/capability queries, and reset handling.
- Risks: much functionality is partial or stubbed (`ca_get_slot_descr`, simplistic read/write ops, several “will implement soon” comments). Message parsing/rewriting uses fixed-size buffers and limited validation, especially around ASN.1 lengths and copied payloads.
- Study notes: this is not a generic CI stack; it is a narrow translation layer over the DST MCU protocol. The `state->messages` buffer doubles as cache and reply storage, so later `CA_GET_MSG` behavior depends on prior commands.

## `sources/bpf-next/drivers/media/pci/bt8xx/dst_ca.h`
- Purpose: CA-related constants and a tiny private wrapper struct for DST CA support.
- Important symbols/config: EN50221 tag constants like `CA_APP_INFO_ENQUIRY`, `CA_INFO`, `CA_PMT`, `CA_PMT_REPLY`; retry count `RETRIES`; `struct dst_ca_private`.
- Dependencies: depends on `struct dst_state` and `struct dvb_device` declarations from sibling headers.
- Integration role: shared symbolic values for `dst_ca.c` and any DST CA-adjacent code.
- Risks: mostly a constants header; the main practical risk is silent divergence if command tag values do not match the DST firmware’s expectations.
- Study notes: useful mainly when decoding the message switches in `dst_ca.c`.

## `sources/bpf-next/drivers/media/pci/bt8xx/dst_common.h`
- Purpose: shared state and capability definitions for DST frontend and CA code.
- Important symbols/config: type flags such as `DST_TYPE_HAS_TS188`, `DST_TYPE_HAS_FW_*`, `DST_TYPE_HAS_VLF`, feature flags like `DST_TYPE_HAS_CA`, GPIO/PIO constants, protocol constants (`GET_REPLY`, `ACK`, `FIXED_COMM`), and the central `struct dst_state`.
- Dependencies: DVB frontend core, bt878 bridge header, `dst_ca.h`.
- Integration role: this is the contract between `dst.c`, `dst_ca.c`, and the bt878 bridge integration. `struct dst_state` holds transport handles, tuning parameters, decoded status, firmware identity, buffers, and CA attachment.
- Risks: `struct dst_state` mixes frontend configuration, decoded runtime status, protocol buffers, and device identity; many fields are interpreted differently depending on `dst_type` and `type_flags`.
- Study notes: keep the meaning of `type_flags` separate from `dst_hw_cap`: the first mostly describes firmware/protocol behavior, the second advertised hardware features.

## `sources/bpf-next/drivers/media/pci/bt8xx/dst_priv.h`
- Purpose: private bt878 bridge control ABI for DST support.
- Important symbols/config: `struct dst_gpio_enable`, `struct dst_gpio_output`, `struct dst_gpio_read`, `union dst_gpio_packet`; command IDs `DST_IG_ENABLE`, `DST_IG_WRITE`, `DST_IG_READ`, `DST_IG_TS`; bridge callback declaration `bt878_device_control`.
- Dependencies: relies on `struct bt878` being implemented elsewhere.
- Integration role: `dst.c` uses this miniature command protocol to toggle GPIO direction/output, read input state, and set transport packet size on the bt878 side.
- Risks: this is a thin binary/control boundary; command IDs and union layout must exactly match the bt878-side implementation. There is no type-safe separation between different packet interpretations.
- Study notes: understanding `dst_gpio_outb`/`dst_gpio_inb` in `dst.c` is easier once this header’s union packing is clear.
