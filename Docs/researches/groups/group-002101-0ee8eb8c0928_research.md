## `sources/bpf-next/drivers/media/common/b2c2/flexcop-hw-filter.c`
- Purpose: programs FlexCop hardware TS filtering state: per-PID filters, group/full-TS mode, null filtering, MAC filtering, and stream enable/disable.
- Important symbols: `flexcop_pid_feed_control()` is the exported demux hook; `flexcop_hw_filter_init()` clears PID slots and installs default filter state; `flexcop_pid_control()` maps logical feed indexes onto the first 6 fixed PID registers plus optional indexed PID slots; `pid_ctrl(...)` is the register-update macro for the first six special PID registers.
- Dependencies: relies on `struct flexcop_device` callbacks `read_ibi_reg`/`write_ibi_reg`, hardware capability flags like `skip_6_hw_pid_filter` and `has_32_hw_pid_filter`, and DVB core `struct dvb_demux_feed`.
- Integration role: called from `flexcop.c` demux `start_feed`/`stop_feed`; also cooperates with device-specific `stream_control()` and block reset helpers to switch hardware between filtered mode and full transport-stream delivery.
- Risks: `feedcount`/`extra_feedcount` must stay balanced across start/stop calls; PID `0x2000` is treated specially as “whole stream”; the first six hardware PID filters are known-buggy on some boards and are skipped by index remapping; disabling the last feed resets block 300 and reinitializes filters, so stale state is intentionally discarded.
- Study notes: “full TS” is implemented via `pid_filter_30c` group mask control, not by disabling receive entirely; disabling a PID writes `0x1fff`, the DVB null PID sentinel used here as an unused slot marker.

## `sources/bpf-next/drivers/media/common/b2c2/flexcop-i2c.c`
- Purpose: implements FlexCop’s internal 2-wire/I2C engine and exposes three Linux `i2c_adapter`s for demod, EEPROM, and tuner paths.
- Important symbols: `flexcop_i2c_request()` is the exported chunked read/write primitive; `flexcop_master_xfer()` adapts Linux `i2c_msg` sequences onto that primitive; `flexcop_i2c_operation()` polls `tw_sm_c_100` until `st_done` or ACK failure.
- Dependencies: uses FlexCop register unions (`tw_sm_c_100`, `tw_sm_c_104`), Linux I2C core, `fc->i2c_mutex`, and the per-port `struct flexcop_i2c_adapter`.
- Integration role: `flexcop_i2c_init()` registers three buses used later by frontend, tuner, and EEPROM code; `flexcop.c` initializes I2C before reading EEPROM MAC data.
- Risks: transfer size is hard-limited to 4 bytes per transaction and larger requests are split; probe-style 0/1-byte reads are faked as success for compatibility; `no_base_addr` and `FC_SKY_REV27` hacks encode board-specific protocol quirks; all errors collapse to `-EREMOTEIO`, so diagnostics are mostly debug-log driven.
- Study notes: the hardware encodes `total_bytes` as `len - 1`; writes preload `tw_sm_c_104` before kicking `tw_sm_c_100`; combined write-then-read Linux I2C transactions are recognized by adjacent message pairing.

## `sources/bpf-next/drivers/media/common/b2c2/flexcop-misc.c`
- Purpose: identifies chip revision/capabilities and formats human-readable device descriptions.
- Important symbols: `flexcop_determine_revision()` reads `misc_204` and sets `fc->rev` plus `fc->has_32_hw_pid_filter`; `flexcop_device_name()` prints device/bus/revision text using static lookup tables.
- Dependencies: depends on register layout in `flexcop_ibi_value`, plus `fc->dev_type` and `fc->bus_type` enums defined elsewhere.
- Integration role: revision detection runs during `flexcop_device_initialize()` before SRAM/filter setup; name reporting is the final initialization status message.
- Risks: unknown revision values only log an error and leave `fc->rev` potentially at default/unknown; the device/bus name tables assume enum values stay in sync.
- Study notes: `Rev_N_sig_caps` is interpreted as presence of 32 extra hardware PID filters, which materially changes PID programming paths in `flexcop-hw-filter.c`.

## `sources/bpf-next/drivers/media/common/b2c2/flexcop-reg.h`
- Purpose: central register/enum definition layer for FlexCop chips, including endianness-selected register-union layout and register-address constants.
- Important symbols: enums for `flexcop_revision_t`, `flexcop_device_type_t`, bus type, I2C ports, SRAM destinations/speeds/types, DMA indexes, and the `flexcop_ibi_register` register map; `flexcop_set_ibi_value()` macro performs read-modify-write of a named bitfield.
- Dependencies: includes either `flexcop_ibi_value_le.h` or `_be.h` based on compile-time endianness; exports `ibi_zero`.
- Integration role: every FlexCop source file depends on these symbolic register names and bitfield unions instead of open-coded masks.
- Risks: the macro assumes a local variable named `fc`; register enums must match silicon addresses exactly; endian split means any mismatch between generated LE/BE layouts would be catastrophic at runtime.
- Study notes: this file is the ABI contract between driver code and hardware register layout; reading it first clarifies later `v.reg.field` access patterns.

## `sources/bpf-next/drivers/media/common/b2c2/flexcop-sram.c`
- Purpose: configures external SRAM type, routing, and WAN/SRAMDMA control bits for FlexCop chips.
- Important symbols: `flexcop_sram_init()` selects SRAM chip mode from chip revision; `flexcop_sram_set_dest()` programs `sram_dest_reg_714`; `flexcop_wan_set_speed()` and `flexcop_sram_ctrl()` expose simple exported register controls.
- Dependencies: uses revision info from `flexcop_determine_revision()`, register fields in `wan_ctrl_reg_71c` and `sram_dest_reg_714`, and `udelay`.
- Integration role: SRAM initialization is part of device bring-up in `flexcop_device_initialize()`; destination and control exports are likely used by bus-specific DMA/transport code not shown here.
- Risks: FlexCop II/IIb reject `FC_SRAM_DEST_TARGET_FC3_CA`; there is an unconditional `udelay(1000)` with a FIXME, implying uncertain hardware timing requirements; large commented-out legacy detection code is not compiled and should not be assumed active.
- Study notes: visible live code is minimal and revision-driven; the `#if 0` block is historical reference for raw SRAM probing, not current behavior.

## `sources/bpf-next/drivers/media/common/b2c2/flexcop.c`
- Purpose: main FlexCop core module: module params, DVB demux plumbing, reset/bring-up, and shared allocation/exported helpers.
- Important symbols: `flexcop_device_initialize()` is the core init sequence; `flexcop_dvb_init()` wires DVB adapter/demux/net/frontend objects; `flexcop_reset()` and `flexcop_reset_block_300()` perform hardware block resets; `flexcop_pass_dmx_*()` feed packets into software demux.
- Dependencies: Linux DVB core, module parameter APIs, FlexCop helpers from sibling files, and device callbacks like `get_mac_addr`, `stream_control`, `read_ibi_reg`, `write_ibi_reg`.
- Integration role: orchestrates full chip setup order: hard reset, revision detect, SRAM/filter init, DVB adapter, I2C, MAC address load, frontend init. It also installs feed callbacks that ultimately drive hardware PID control.
- Risks: init ordering matters, especially I2C before EEPROM/MAC read; `flexcop_sram_init()` return value is ignored here, unlike later init stages; reset uses magic constants (`0xb2`, `0xc259`) taken from hardware spec; `ibi_zero` is global mutable state initialized here.
- Study notes: this file is the best entry point for understanding subsystem ownership and call flow; bus-specific portions are abstracted through `struct flexcop_device`.

## `sources/bpf-next/drivers/media/common/b2c2/flexcop.h`
- Purpose: private umbrella header for FlexCop chip sources, mainly defining debug/logging wrappers on top of `flexcop-common.h`.
- Important symbols: `b2c2_flexcop_debug` extern and `deb_*` macros (`deb_info`, `deb_i2c`, `deb_ts`, etc.) gated by `CONFIG_DVB_B2C2_FLEXCOP_DEBUG`.
- Dependencies: requires `flexcop-common.h` for core type declarations and probably printk helpers.
- Integration role: included by all FlexCop C files to standardize logging behavior and shared private declarations.
- Risks: debug macros compile to `no_printk()` when disabled, so code must not rely on side effects inside logging arguments.
- Study notes: log level bits match the module parameter description in `flexcop.c`.

## `sources/bpf-next/drivers/media/common/b2c2/flexcop_ibi_value_be.h`
- Purpose: big-endian generated register union describing the entire FlexCop IBI register space as named bitfields.
- Important symbols: `typedef union flexcop_ibi_value` with one `raw` u32 view plus per-register structs like `ctrl_208`, `misc_204`, `tw_sm_c_100`, `pid_filter_*`, `sram_dest_reg_714`, `wan_ctrl_reg_71c`.
- Dependencies: selected by `flexcop-reg.h` when `__BIG_ENDIAN` is defined.
- Integration role: enables source files to read/write hardware registers by semantic field name instead of manual masks/shifts.
- Risks: autogenerated bitfield layout must exactly match hardware and compiler bitfield ordering assumptions; any source that reuses union storage across registers must ensure only the intended struct view is used.
- Study notes: compare with the LE variant to understand how the same logical names map onto opposite bit ordering; this is pure hardware ABI description, not logic.

## `sources/bpf-next/drivers/media/common/b2c2/flexcop_ibi_value_le.h`
- Purpose: little-endian generated register union for the same FlexCop IBI register set.
- Important symbols: same `flexcop_ibi_value` union and named register views as the BE file, but with reversed bitfield ordering suitable for LE architectures.
- Dependencies: selected by `flexcop-reg.h` when `__LITTLE_ENDIAN` is defined.
- Integration role: this is the likely active layout on common x86 systems; all FlexCop register manipulation in this subset depends on these field names.
- Risks: bitfield portability is compiler/ABI-sensitive; many live codepaths assume field names like `Rcv_Data_sig`, `PID_enable_bit`, or `sram_chip` map correctly here.
- Study notes: useful reference when tracing register writes in `flexcop-hw-filter.c`, `flexcop-i2c.c`, and `flexcop-sram.c`.

## `sources/bpf-next/drivers/media/common/cx2341x.c`
- Purpose: shared control/model code for cx23415/16/18 encoder devices, spanning legacy ext-ctrl handling and newer V4L2 control-handler integration.
- Important symbols: `cx2341x_mpeg_ctrls[]` publishes supported control IDs; `default_params` defines encoder defaults; `cx2341x_ctrl_query()`, `cx2341x_ext_ctrls()`, and `cx2341x_update()` implement the old API; `cx2341x_handler_init()`, `cx2341x_handler_setup()`, `cx2341x_s_ctrl()` implement the newer clustered V4L2 control path.
- Dependencies: V4L2 control framework, MPEG control IDs, `struct cx2341x_mpeg_params`, and a mailbox callback `cx2341x_mbox_func` used to send firmware commands like `CX2341X_ENC_SET_BIT_RATE`.
- Integration role: acts as the policy/translation layer between generic V4L2 controls and encoder firmware mailbox commands, including derived constraints like MPEG-1 forcing CBR and B-frame/GOP coupling.
- Risks: there are two control implementations to keep behaviorally aligned; many constraints are implicit cross-control mutations; audio property packing uses magic bit placements; `cx2341x_try_ctrl()` mutates sibling control values as part of clustering, so callers must use standard V4L2 control semantics.
- Study notes: study in three passes: control metadata (`*_get_name/menu/fill/query`), state mutation/validation (`*_set_ctrl`, `v4l2_ctrl_check`), then hardware command emission (`cx2341x_update`, `cx2341x_s_ctrl`).

## `sources/bpf-next/drivers/media/common/cypress_firmware.c`
- Purpose: downloads firmware images into Cypress AN2135/AN2235/FX2 USB controllers by writing firmware records directly into device memory and toggling CPU reset.
- Important symbols: `usb_cypress_writemem()` wraps vendor request `0xa0`; `cypress_get_hexline()` parses one firmware record into `struct hexline`; `cypress_load_firmware()` stops CPU, writes all records, then restarts CPU.
- Dependencies: Linux USB control messaging, firmware loader API, and controller metadata from the local `cypress[]` table (`cs_reg` differs between FX1/FX2 families).
- Integration role: generic helper for DVB USB-style devices that ship with RAM-loaded Cypress controllers.
- Risks: parser assumes a packed binary representation of Intel-HEX-like lines rather than text; checksum is parsed but never validated; `type` indexes directly into `cypress[]` without local bounds checking; partial USB transfers are treated as hard errors.
- Study notes: the essential hardware contract is “write `1` to CPU CS register, stream records, write `0` back”; extended linear-address records are partially supported by folding high address bytes into `hx->addr`.

## `sources/bpf-next/drivers/media/common/cypress_firmware.h`
- Purpose: header for Cypress firmware loading helpers and record structure.
- Important symbols: controller type constants `CYPRESS_AN2135`, `CYPRESS_AN2235`, `CYPRESS_FX2`; `struct hexline`; `cypress_load_firmware()` prototype.
- Dependencies: expects USB and firmware types from includers.
- Integration role: small public interface consumed by device-specific USB drivers wanting generic Cypress RAM firmware loading.
- Risks: `struct hexline.data[255]` assumes maximum record payload size; there is no public validation helper, so all parsing semantics live in the C file.
- Study notes: the header intentionally exposes the record struct even though only the implementation currently uses it.

## `sources/bpf-next/drivers/media/common/saa7146/Kconfig`
- Purpose: build-time configuration for generic SAA7146 core and optional video/VBI layer.
- Important symbols: `VIDEO_SAA7146` depends on `I2C && PCI`; `VIDEO_SAA7146_VV` depends on `VIDEO_DEV`, selects `VIDEOBUF2_DMA_SG` and `VIDEO_SAA7146`.
- Dependencies: Linux Kconfig symbol graph.
- Integration role: splits pure core/I2C support from higher-level V4L2 capture support.
- Risks: enabling `VIDEO_SAA7146_VV` implicitly pulls in the core; no user-facing prompt strings here, so these are usually selected by board drivers.
- Study notes: `VIDEOBUF2_DMA_SG` selection explains later reliance on `vb2_dma_sg_*` helpers.

## `sources/bpf-next/drivers/media/common/saa7146/Makefile`
- Purpose: object composition for SAA7146 common code.
- Important symbols: `saa7146-objs := saa7146_i2c.o saa7146_core.o`; `saa7146_vv-objs := saa7146_fops.o saa7146_video.o saa7146_hlp.o saa7146_vbi.o`.
- Dependencies: tied to `CONFIG_VIDEO_SAA7146` and `CONFIG_VIDEO_SAA7146_VV`.
- Integration role: builds core and video/VBI support as separate modules/objects, mirroring the Kconfig split.
- Risks: file grouping shows `saa7146_hlp.c` is only present with VV support, even though it contains core capture-engine programming logic.
- Study notes: useful map for understanding which files form the minimal PCI/I2C core versus the full V4L2 stack.

## `sources/bpf-next/drivers/media/common/saa7146/saa7146_core.c`
- Purpose: generic PCI core for SAA7146 devices: probe/remove, IRQ dispatch, DEBI wait helpers, GPIO, DMA page-table helpers, and extension registration.
- Important symbols: `saa7146_init_one()`/`saa7146_remove_one()` manage PCI lifecycle; `interrupt_hw()` demultiplexes extension, video/VBI, and I2C interrupts; `saa7146_vmalloc_build_pgtable()` and friends create DMA page tables; `saa7146_register_extension()` exposes the extension model.
- Dependencies: PCI, DMA-coherent APIs, `media/drv-intf/saa7146.h`, and extension callbacks (`probe`, `attach`, `detach`, `irq_func`).
- Integration role: base layer used by board-specific SAA7146 drivers; exports helpers for video, I2C, and extension modules to share one hardware abstraction.
- Risks: probe path has many staged allocations and cleanup labels; extension callbacks are trusted heavily; IRQ handler disables unexpected interrupt sources permanently; `sprintf(dev->name, ...)` assumes buffer sizing in the struct definition.
- Study notes: the extension architecture is central: generic core owns PCI/IRQ/DMA, while per-board modules plug behavior through `struct saa7146_extension`.

## `sources/bpf-next/drivers/media/common/saa7146/saa7146_fops.c`
- Purpose: common V4L2/VB2 file-ops and queue-management layer for SAA7146 video/VBI devices.
- Important symbols: resource helpers `saa7146_res_get()`/`saa7146_res_free()`; DMA queue helpers `saa7146_buffer_queue()`, `saa7146_buffer_finish()`, `saa7146_buffer_next()`, `saa7146_buffer_timeout()`; `saa7146_vv_init()` sets up V4L2 device, controls, defaults, and callback wiring; `saa7146_register_device()` binds a `video_device` to a prepared VB2 queue.
- Dependencies: V4L2, vb2, common capture/VBI ops from sibling files, `struct saa7146_vv`, and extension-provided ioctl/vbi write hooks.
- Integration role: shared scaffolding used by both video and VBI pipelines; this is where the V4L2 device, control handler, and queue types are tied into the generic core.
- Risks: `saa7146_res_get()` has duplicated tests on the same bitmask, so the “locked vs already allocated” distinction is not actually real in this code; buffer sequencing relies on spinlock discipline; `vbi_write` delegation is only available for VBI TX-style devices.
- Study notes: this file is the ownership boundary between generic queue lifecycle and the lower-level programming done in `saa7146_hlp.c`, `saa7146_video.c`, and `saa7146_vbi.c`.

## `sources/bpf-next/drivers/media/common/saa7146/saa7146_hlp.c`
- Purpose: low-level capture-engine programming helpers for scaling, output format, DMA register programming, and RPS script generation.
- Important symbols: `calculate_h_scale_registers()` and `calculate_v_scale_registers()` encode the chip’s scaler math/tables; `saa7146_write_out_dma()` pushes a `saa7146_video_dma` descriptor into DMA registers; `saa7146_set_capture()` computes window/format/DMA setup and launches RPS0 capture.
- Dependencies: `saa7146_vv` state (standard, flips, current source/sync), register macros, format metadata from `saa7146_video.c`, and hardware-specific coefficient tables embedded in this file.
- Integration role: this is the hardware programming backend invoked when a queued video buffer becomes active.
- Risks: many “fixme” comments around alternate fields, bytesperline for planar formats, and vflip interactions; scaling formulas are hardware-specific and opaque; planar capture assumes page-table layout conventions established elsewhere.
- Study notes: focus on call chain `saa7146_set_capture()` -> format/scaler helpers -> DMA programming -> `program_capture_engine()`; the coefficient tables are implementation data, not policy.

## `sources/bpf-next/drivers/media/common/saa7146/saa7146_i2c.c`
- Purpose: implements the SAA7146 hardware I2C master, including message packing, reset/recovery, polled or IRQ-driven transfer completion, and adapter preparation.
- Important symbols: `saa7146_i2c_msg_prepare()` encodes a batch of `i2c_msg`s into controller words; `saa7146_i2c_writeout()` executes one encoded word and interprets status bits; `saa7146_i2c_transfer()` handles retries and cleanup; `saa7146_i2c_adapter_prepare()` initializes an adapter instance and controller bitrate.
- Dependencies: SAA7146 register interface, extension flags such as `SAA7146_USE_I2C_IRQ` and `SAA7146_I2C_SHORT_DELAY`, Linux I2C core, waitqueue/mutex support.
- Integration role: exported as the shared I2C implementation for SAA7146-based board drivers; the core exports `saa7146_i2c_adapter_prepare()`.
- Risks: retry behavior differs for address errors depending on IRQ mode; revision-0 silicon gets a special register-clearing tail because unrelated uploads can corrupt I2C state; buffer space is capped by `SAA7146_I2C_MEM`; read cleanup writes back all bytes, not only actual read positions.
- Study notes: the controller uses a compact 3-bytes-per-u32 command format with START/CONT/STOP tags; understanding prepare/writeout/reset is enough to reason about most failures.

## `sources/bpf-next/drivers/media/common/saa7146/saa7146_vbi.c`
- Purpose: VBI capture path for SAA7146, including a hardware workaround for buggy BRS acquisition, VB2 queue ops, DMA3/RPS1 setup, and IRQ completion.
- Important symbols: `vbi_workaround()` is the notable hardware workaround sequence; `saa7146_set_vbi_capture()` programs DMA3 and RPS1 for one VBI buffer; `vbi_begin()`/`vbi_stop()` manage capture lifetime; `vbi_qops` defines the VB2 contract.
- Dependencies: shared queue helpers from `saa7146_fops.c`, DMA page-table helpers, RPS macros/registers, `struct saa7146_vv`, and extension flags such as `SAA7146_USE_PORT_B_FOR_VBI`.
- Integration role: complements the regular video path with a separate DMA3-based VBI streaming pipeline registered by `saa7146_vv_init()`.
- Risks: PAL-centric constants are hard-coded (`1728`, line starts/counts); workaround behavior is explicitly underexplained and experimental; only one plane is exposed to userspace but an internal page table is placed in `buf->pt[2]`; stop paths must tear down timers and IRQ state carefully.
- Study notes: this file is strongly hardware-quirk driven; study `vbi_begin()` and `vbi_workaround()` before looking at queue ops.

## `sources/bpf-next/drivers/media/common/saa7146/saa7146_video.c`
- Purpose: video capture format handling, VB2 queue ops, V4L2 ioctl implementation, and video-buffer pagetable construction for SAA7146.
- Important symbols: `formats[]` defines supported packed/planar pixel formats and hardware translation codes; `saa7146_pgtable_build()` builds one or three DMA page tables depending on planar layout; `vidioc_try_fmt_vid_cap()` constrains frame sizes/fields/stride; `video_begin()`/`video_end()` manage capture resources; `video_qops` defines buffer lifecycle.
- Dependencies: V4L2 core, vb2 DMA-SG, format metadata consumed by `saa7146_hlp.c`, and device state in `struct saa7146_vv`.
- Integration role: user-facing video ioctl layer above the capture-engine helpers; paired with `saa7146_set_capture()` when queued buffers activate.
- Risks: planar pagetable splitting relies on image-size arithmetic and assumes contiguous page-table semantics; several comments call out hardware inability to do packed byte-swapped formats; standard changes are blocked while either video or VBI streaming is active.
- Study notes: the format table and `saa7146_pgtable_build()` are the key ABI pieces because they define how userspace buffer layouts map onto the chip’s DMA engines.

## `sources/bpf-next/drivers/media/common/siano/Kconfig`
- Purpose: configuration symbols for Siano mobile digital TV common code, RC support, and optional debugfs statistics dumping.
- Important symbols: `SMS_SIANO_MDTV` core tristate; `SMS_SIANO_RC` gated on `RC_CORE`; `SMS_SIANO_DEBUGFS` gated on `DEBUG_FS` and equality of USB/SDIO driver enablement.
- Dependencies: DVB core, DMA support, RC core, media common options, and transport-specific Siano drivers.
- Integration role: controls whether the common `smsmdtv`/`smsdvb` objects and optional RC/debugfs pieces are built.
- Risks: `SMS_SIANO_DEBUGFS` has a stricter dependency (`SMS_USB_DRV = SMS_SDIO_DRV`) than the others; RC support is a bool, not tristate, so it is compiled into the common module when enabled.
- Study notes: build graph matters because the Makefile conditionally appends objects based on these symbols.

## `sources/bpf-next/drivers/media/common/siano/Makefile`
- Purpose: object composition for Siano common media drivers.
- Important symbols: `smsmdtv-objs := smscoreapi.o sms-cards.o smsendian.o`; `smsdvb-objs := smsdvb-main.o`; optional `smsir.o` and `smsdvb-debugfs.o` are appended conditionally.
- Dependencies: `CONFIG_SMS_SIANO_MDTV`, `CONFIG_SMS_SIANO_RC`, and `CONFIG_SMS_SIANO_DEBUGFS`.
- Integration role: splits shared transport/core logic (`smsmdtv`) from DVB frontend integration (`smsdvb`).
- Risks: RC and debugfs features are compiled by object list mutation rather than separate modules, so symbol boundaries live inside the same final modules.
- Study notes: `sms-cards.c` belongs to `smsmdtv`, confirming board policy is shared across frontends/transports.

## `sources/bpf-next/drivers/media/common/siano/sms-cards.c`
- Purpose: board database and board-specific policy hooks for Siano SMS1xxx-family devices.
- Important symbols: `sms_boards[]` maps board IDs to names, firmware names, default modes, GPIO wiring, MTU, crystal, and RC map; `sms_get_board()` exposes lookup; `sms_board_setup()`, `sms_board_power()`, `sms_board_led_feedback()`, and `sms_board_lna_control()` implement board-specific GPIO actions.
- Dependencies: `smscoreapi.h` services like `smscore_get_board_id`, `smscore_configure_gpio`, `smscore_set_gpio`, `smscore_led_state`; RC map names from `smsir.h`.
- Integration role: central policy table used by core/USB/SDIO drivers to choose firmware, defaults, GPIO behavior, and follow-up module loading (`sms_board_load_modules()` requests `smsdvb`).
- Risks: many board events in `sms_board_event()` are no-ops today; GPIO pin `0` is treated as invalid and negative pins mean inverted logic; `BUG_ON` in `sms_get_board()` makes board ID validation non-recoverable.
- Study notes: most interesting behavior is concentrated in Hauppauge variants; generic Siano boards often just contribute identification/default-mode metadata.

## `sources/bpf-next/drivers/media/common/siano/sms-cards.h`
- Purpose: public board-definition header for the Siano common layer.
- Important symbols: board ID constants, `struct sms_board_gpio_cfg`, `struct sms_board`, board-event enum, LED state constants, and prototypes for board policy helpers.
- Dependencies: `smscoreapi.h`, USB headers, and `smsir.h`.
- Integration role: shared type contract between `sms-cards.c` and the rest of the Siano stack; board structs bundle both static metadata and GPIO wiring.
- Risks: many fields are plain `int`/`char *` without const qualification, so callers could mutate board definitions accidentally; the board ID space is manual and must match the table order in `sms-cards.c`.
- Study notes: this header is the schema for the board database; reading it first makes the large initializer table in `sms-cards.c` easier to parse.
