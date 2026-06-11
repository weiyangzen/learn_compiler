## `sources/bpf-next/drivers/staging/media/ipu7/ipu7.c`
- Purpose: top-level Intel IPU7 PCI driver. It binds the PCI function, selects per-generation static platform data (`ipu7*_*_ipdata`), initializes ISYS/PSYS auxiliary bus devices plus MMUs, loads CPD firmware, maps firmware code, wires IRQ/reset/PM, and tears everything down.
- Important symbols/config: large `ipu7p5_*`, `ipu7_*`, `ipu8_*` `ipu_isys_internal_pdata`/`ipu_psys_internal_pdata` tables encode MMU/ZLX/UAO topology, CDC FIFO tuning, DMEM/SPC offsets, and CSI GPREG base; `ipu7_*_buttress_ctrl` describes per-subsystem power/workpoint registers; `ipu_internal_pdata_init()` patches shared fields like CSI port offsets and stream count.
- Dependencies/integration: depends on buttress, bus, MMU, CPD, DMA, bridge, and platform register headers. `ipu7_isys_init()`/`ipu7_psys_init()` create `ipu7_bus_device`s and `ipu7_mmu_init()` instances; `ipu7_pci_probe()` coordinates firmware validation/authentication and runtime PM; `ipu7_dump_fw_error_log()` exports a buttress GP register snapshot for other IPU7 code.
- Risks: `ipu7_pci_tbl[]` advertises only `IPU7_PCI_ID` and `IPU7P5_PCI_ID` even though probe handles `IPU8_PCI_ID`, so IPU8 will not bind through normal PCI matching from this file alone. `ipu_internal_pdata_init()` mutates global static pdata, which is awkward for multi-device concurrency. Secure/non-secure firmware paths rely on state set elsewhere. `is_es` is read from firmware node but unused.
- Study notes: the bulk of the file is hardware description, not control flow. The critical runtime path is `probe -> buttress init -> firmware request/validate -> isys/psys auxdev init -> fw code mapping/auth -> runtime PM enable`. Error unwinding is manual and worth tracing carefully.

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7.h`
- Purpose: shared IPU7 core header defining firmware names, PCI IDs, hardware-version helpers, MMU/ZLX/UAO capacity limits, firmware code address window, and the main `ipu7_device`/platform-data structs consumed by `ipu7.c` and related subsystems.
- Important symbols/config: `enum ipu_version`, `IPU7/7P5/8_FIRMWARE_NAME`, `IPU_FW_CODE_REGION_*`, `IPU_DMA_MASK`, `IPU_MMU_ADDR_BITS[_NON_SECURE]`, and the layout structs `ipu7_mmu_hw`, `ipu7_hw_variants`, `ipu_isys_internal_pdata`, `ipu_psys_internal_pdata`.
- Dependencies/integration: includes PCI/types/list and `ipu7-buttress.h`; exposes init/logging APIs `ipu_internal_pdata_init()` and `ipu7_dump_fw_error_log()`. The MMU config array sizes here constrain all static tables in `ipu7.c`.
- Risks/study notes: this header mixes generic core state with very hardware-specific table shapes, so any MMU stream-count change must stay within the fixed maxima (`IPU_MMU_MAX_*`, `IPU_UAO_PLANE_MAX_NUM`). `request_cpd_fw()` is declared but not implemented in the visible subset.

## `sources/bpf-next/drivers/staging/media/max96712/Kconfig`
- Purpose: build toggle for the MAX96712/MAX96724 GMSL2 deserializer V4L2 subdevice.
- Important config: `CONFIG_VIDEO_MAX96712` is tristate, depends on `I2C`, `OF_GPIO`, `VIDEO_DEV`, and selects `V4L2_FWNODE`, `VIDEO_V4L2_SUBDEV_API`, `MEDIA_CONTROLLER`.
- Integration role: enables compilation of `max96712.o` as module `max96712`.
- Study notes: the dependency set matches an OF-described I2C bridge/subdev driver with media-controller graph integration.

## `sources/bpf-next/drivers/staging/media/max96712/Makefile`
- Purpose: Kbuild glue for the MAX96712 driver.
- Important config: `obj-$(CONFIG_VIDEO_MAX96712) += max96712.o`.
- Integration role: ties the single-source driver to the Kconfig symbol.
- Study notes: no split objects or feature-specific compilation paths.

## `sources/bpf-next/drivers/staging/media/max96712/max96712.c`
- Purpose: simple V4L2 subdevice driver for Maxim MAX96712/MAX96724 acting mainly as a CSI-2 pattern generator / bridge endpoint with DT-parsed MIPI bus configuration.
- Important symbols/config: `struct max96712_info` supplies per-chip DPLL frequency and `DEBUG_EXTRA` support; `max96712_mipi_configure()` programs D-PHY/C-PHY mode, lane polarity, and link frequency; `max96712_pattern_enable()` emits a fixed 1920x1080@30 checkerboard or gradient test stream; controls expose `V4L2_CID_PIXEL_RATE` and `V4L2_CID_TEST_PATTERN`.
- Dependencies/integration: uses I2C `regmap`, GPIO optional `"enable"`, OF graph + `v4l2_fwnode_endpoint_parse()`, and registers as a media-entity bridge source pad via async subdev registration.
- Risks: `.set_fmt = v4l2_subdev_get_fmt` looks wrong and effectively makes format setting a getter alias. `gpiod_set_consumer_name()` / `gpiod_set_value_cansleep()` are called even when the optional GPIO may be `NULL`. DT parsing hardcodes endpoint ID `4`. Most register writes ignore failures because helpers log but callers do not propagate errors.
- Study notes: this driver does not negotiate real incoming GMSL links in the visible code; it mainly configures the MIPI transmitter side and emits synthetic video.

## `sources/bpf-next/drivers/staging/media/meson/vdec/Kconfig`
- Purpose: build toggle for the Amlogic Meson mem2mem video decoder.
- Important config: `CONFIG_VIDEO_MESON_VDEC` depends on `VIDEO_DEV && HAS_DMA`, `ARCH_MESON || COMPILE_TEST`, and selects `VIDEOBUF2_DMA_CONTIG`, `V4L2_MEM2MEM_DEV`, `MESON_CANVAS`.
- Integration role: enables the `meson-vdec` platform driver stack.
- Study notes: capability scope in help text is GXBB/GXL/GXM; later code also handles G12A/SM1 via DT match.

## `sources/bpf-next/drivers/staging/media/meson/vdec/Makefile`
- Purpose: Kbuild aggregation for the Meson decoder stack.
- Important config: links parser/core/platform objects plus codec backends (`codec_mpeg12`, `codec_h264`, `codec_hevc_common`, `codec_vp9`) into `meson-vdec.o`.
- Integration role: reveals the code split between core plumbing, hardware blocks (`vdec_1`, `vdec_hevc`), and codec-specific firmware protocols.
- Study notes: H.264/VP9 share helpers rather than each owning a full hardware pipeline implementation.

## `sources/bpf-next/drivers/staging/media/meson/vdec/codec_h264.c`
- Purpose: H.264 codec backend for the Meson VDEC_1 firmware interface. It loads extended firmware, allocates work buffers, interprets scratch-register protocol, reports source changes, and returns decoded buffers.
- Important symbols/config: fixed buffer sizes (`SIZE_EXT_FW`, `SIZE_WORKSPACE`, `SIZE_SEI`), firmware mailbox command IDs (`CMD_SRC_CHANGE`, `CMD_FRAMES_READY`, etc.), `eos_sequence` used for drain, `codec_h264_resume()` which allocates MV-reference memory based on parsed macroblock dimensions and `max_refs`.
- Dependencies/integration: plugs into `struct amvdec_codec_ops`; relies on DOS scratch registers from `dos_regs.h` and helper APIs like `amvdec_src_change()`, `amvdec_dst_buf_done_idx()`, `amvdec_set_canvases()`.
- Risks: `codec_h264_start()` leaks `workspace_vaddr` if SEI allocation fails. `codec_h264_resume()` allocates `ref_vaddr` without freeing an earlier allocation, so repeated resume/source-change cycles can leak. Buffer and aspect-ratio parsing fully trust firmware scratch contents.
- Study notes: the firmware owns most decode state; the host-side code mainly allocates memory, translates scratch registers, and matches decoded frames back to vb2 buffers via offsets.

## `sources/bpf-next/drivers/staging/media/meson/vdec/codec_h264.h`
- Purpose: tiny declaration header for the H.264 codec backend.
- Important symbols: exports `codec_h264_ops`.
- Integration role: lets platform/format tables bind H.264 output format to this codec implementation.
- Study notes: no local types; all state is private to `codec_h264.c`.

## `sources/bpf-next/drivers/staging/media/meson/vdec/codec_hevc_common.c`
- Purpose: shared HEVC-style buffer/setup helpers reused by HEVC/VP9 paths, especially for framebuffer compression (FBC), MMU header allocation, parser command tables, and decode-head programming.
- Important symbols/config: `vdec_hevc_parser_cmd[]`; `codec_hevc_setup_decode_head()` configures compressed/uncompressed read mode; `codec_hevc_setup_buffers_*()` programs per-destination-buffer address tables differently for GXBB vs newer GXL+ generations; `codec_hevc_alloc_*` helpers manage FBC and MMU metadata buffers.
- Dependencies/integration: uses `v4l2_m2m_for_each_dst_buf`, vb2 DMA addresses, `hevc_regs.h`, and `codec_hevc_common.h` policy helpers (`codec_hevc_use_fbc/downsample/mmu`).
- Risks: setup functions assume there is at least one ready dst buffer; otherwise the “fill remaining slots with last buffer” logic degenerates to stale/zero addresses. The MMU/FBC policy is intentionally simplistic and tied to helper predicates in the header.
- Study notes: this file is the abstraction layer between generic mem2mem buffers and the HEVC-family hardware address tables; it is reused by VP9 even though the codec syntax is unrelated.

## `sources/bpf-next/drivers/staging/media/meson/vdec/codec_hevc_common.h`
- Purpose: shared declarations/policy helpers for HEVC-family codecs.
- Important symbols/config: parser skip constants, `VDEC_HEVC_PARSER_CMD_LEN`, `MAX_REF_PIC_NUM`, `struct codec_hevc_common`, and inline policy helpers deciding when FBC/downsample/MMU are used.
- Dependencies/integration: consumed by VP9 and likely HEVC-specific code outside this subset.
- Risks/study notes: `codec_hevc_use_fbc()` and `codec_hevc_use_downsample()` currently reduce to `is_10bit`, so 8-bit compressed paths are explicitly not handled.

## `sources/bpf-next/drivers/staging/media/meson/vdec/codec_mpeg12.c`
- Purpose: MPEG-1/2 codec backend for VDEC_1 firmware, with simple workspace allocation, DAR extraction, recycle signaling, EOS marker support, and threaded ISR completion.
- Important symbols/config: firmware scratch register aliases `MREG_*`, `WORKSPACE_OFFSET`, `codec_mpeg12_update_dar()`, and the minimal EOS sequence `00 00 01 B7`.
- Dependencies/integration: uses DOS register helpers and `amvdec_set_canvases()`, `amvdec_set_par_from_dar()`, `amvdec_dst_buf_done_idx()`.
- Risks: buffer index extraction `((reg & 0xf) - 1) & 7` assumes an 8-entry firmware numbering scheme. The “unclear what this means” guard on `MREG_BUFFEROUT` reflects partially reverse-engineered behavior.
- Study notes: compared with H.264/VP9, this backend is straightforward and mostly thin glue over firmware mailboxes.

## `sources/bpf-next/drivers/staging/media/meson/vdec/codec_mpeg12.h`
- Purpose: declaration header for the MPEG-1/2 codec backend.
- Important symbols: exports `codec_mpeg12_ops`.
- Integration role: format tables use this to bind MPEG output format to the backend.
- Study notes: no additional ABI beyond the ops table.

## `sources/bpf-next/drivers/staging/media/meson/vdec/codec_vp9.c`
- Purpose: large VP9 backend running on the HEVC block. It manages workspace layout, parser/RPM state, loop-filter probability adaptation, reference-frame bookkeeping, SAO/MMU/FBC programming, and decoded-frame output/drain.
- Important symbols/config: extensive register aliases onto HEVC scratch space; huge fixed workspace layout (`*_OFFSET`, `SIZE_WORKSPACE`); `union rpm_param` mirrors firmware-parsed VP9 headers; `struct codec_vp9` tracks refs, loop-filter state, FBC/MMU buffers, and current/previous frames; `adapt_coef_probs()` is the software-side VP9 probability adaptation engine.
- Dependencies/integration: reuses `codec_hevc_common` for FBC/MMU buffer management and decode-head setup; uses `amvdec_src_change()`, `amvdec_dst_buf_done()`, `v4l2_m2m` dst queue removal, and HEVC register helpers.
- Risks: `codec_vp9_stop()` frees workspace and FBC buffers but not MMU headers/maps, so MMU mode leaks memory unless another path frees them. `codec_vp9_save_refs()` is explicitly `FIXME` and only logs on resized-stream reference preservation. `codec_vp9_show_existing_frame()` currently only logs, so that VP9 bitstream feature is not actually surfaced here. The reference/list bookkeeping is complex and easy to desynchronize.
- Study notes: this is the most firmware-protocol-heavy file in the subset. The key flow is `threaded_isr -> adapt probs/update refs -> fetch RPM -> maybe source change -> process frame -> program MC/SAO/deblock -> kick decode`.

## `sources/bpf-next/drivers/staging/media/meson/vdec/codec_vp9.h`
- Purpose: declaration header for the VP9 codec backend.
- Important symbols: exports `codec_vp9_ops`.
- Integration role: lets platform format tables attach VP9 to the HEVC-backed backend.
- Study notes: all real state and protocol knowledge live in `codec_vp9.c`.

## `sources/bpf-next/drivers/staging/media/meson/vdec/dos_regs.h`
- Purpose: register map for the legacy DOS/VDEC_1 decode block, including firmware scratch registers, VIFIFO controls, parser-related DOS controls, and reset/power registers.
- Important symbols/config: `AV_SCRATCH_*`, `POWER_CTL_VLD`, `VLD_MEM_VIFIFO_*`, `ASSIST_MBOX1_*`, `DOS_SW_RESET*`, `DOS_MEM_PD_VDEC`.
- Dependencies/integration: shared by VDEC_1 core code and MPEG/H.264 backends.
- Study notes: many codec files alias these generic scratch registers to codec-specific semantics.

## `sources/bpf-next/drivers/staging/media/meson/vdec/esparser.c`
- Purpose: driver for the Amlogic elementary-stream parser that feeds VIFIFO, pads packets with start codes, rewrites VP9 headers into an Amlogic-specific format, queues EOS markers, and rate-limits source submission based on VIFIFO/capture-buffer availability.
- Important symbols/config: parser register definitions; `vp9_update_header()` inserts 16-byte `AMLV` headers per frame; `esparser_pad_start_code()` ensures 4 KiB minimum packets and appends `000001ff`; `esparser_write_data()` triggers parser fetch and waits for ISR completion; `esparser_queue_all_src()` is the session workqueue feeder.
- Dependencies/integration: uses `amvdec_read/write_parser()`, `amvdec_add_ts()/remove_ts()`, `v4l2_m2m` queue helpers, and codec hooks like `num_pending_bufs()` / `eos_sequence()`.
- Risks: `wq` and `search_done` are file-global, so completion state is not per-core/per-session. In VP9 queueing, `num_dst_bufs -= 3` is done on `u32` and can underflow if too few capture buffers are available. `vp9_update_header()` mutates the source buffer in place and fails if the plane is fully packed.
- Study notes: this file is the producer side of timestamp/offset correlation. Understanding `esparser_get_offset()` is important for later `amvdec_dst_buf_done_offset()` matching.

## `sources/bpf-next/drivers/staging/media/meson/vdec/esparser.h`
- Purpose: public declarations for the elementary-stream parser support code.
- Important symbols: `esparser_init()`, `esparser_power_up()`, `esparser_queue_eos()`, `esparser_queue_all_src()`, `ESPARSER_MIN_PACKET_SIZE`.
- Integration role: used by the VDEC core to initialize the parser and schedule input feeding.
- Study notes: the queueing model is async workqueue driven, not direct from `QBUF`.

## `sources/bpf-next/drivers/staging/media/meson/vdec/hevc_regs.h`
- Purpose: register map for the HEVC/VP9 decode engine, parser, motion prediction, deblock, SAO, MMU headers, and associated scratch/mailbox registers.
- Important symbols/config: `HEVC_ASSIST_SCRATCH_*`, parser registers, `HEVC_MPRED_*`, `HEVCD_MPP_ANC2AXI_*`, `HEVC_DBLK_*`, `HEVC_SAO_*`, and MMU-related registers.
- Dependencies/integration: shared by `codec_hevc_common.c`, `codec_vp9.c`, and likely HEVC-specific backend code not shown.
- Study notes: this header is the hardware contract; codec files build their mailbox protocols by overlaying semantic names on these addresses.

## `sources/bpf-next/drivers/staging/media/meson/vdec/vdec.c`
- Purpose: main mem2mem V4L2 driver. It owns session lifecycle, vb2 queues, format negotiation, power sequencing, parser scheduling, IRQ dispatch, source-change/EOS handling, and device registration.
- Important symbols/config: `SIZE_VIFIFO` 16 MiB bitstream ring; `struct vb2_ops vdec_vb2_ops`; `vdec_start_streaming()` allocates VIFIFO and powers on the chosen backend; `vdec_decoder_cmd()` implements drain/stop; `vdec_probe()` wires clocks, resets, IRQs, parser init, and the video device.
- Dependencies/integration: selects `fmt_out->vdec_ops` and `fmt_out->codec_ops` from platform tables; depends heavily on `esparser`, `vdec_helpers`, vb2/v4l2-m2m, Meson canvas, clocks, and DT-based platform matching.
- Risks: only one active session is supported via `core->cur_sess`; additional opens can queue formats but streaming returns `-EBUSY`. In `vdec_try_fmt_common()`, YUV420 capture plane 2 gets `sizeimage = output_size / 2`, which looks inconsistent with plane 1 and likely overallocates. Error handling assumes codec private memory is plain `kfree()`-able after `codec_ops->stop()`.
- Study notes: the runtime state machine is `STOPPED -> INIT -> RUNNING -> NEEDS_RESUME`. Source-change recovery is split between the core (`STATUS_NEEDS_RESUME`, event emission) and codec-specific `resume()` implementations.

## `sources/bpf-next/drivers/staging/media/meson/vdec/vdec.h`
- Purpose: central type/ops header for the Meson decoder stack.
- Important symbols/config: `struct amvdec_core`, `struct amvdec_session`, `struct amvdec_ops`, `struct amvdec_codec_ops`, `struct amvdec_format`, `enum amvdec_status`, `MAX_CANVAS`.
- Dependencies/integration: exposes the contract between the generic mem2mem core, hardware-block backends (`vdec_ops`), and codec backends (`codec_ops`).
- Risks/study notes: `amvdec_codec_ops` splits backend responsibilities cleanly, but lifetime rules are implicit: codec private state is expected to be allocated internally, stopped via `.stop`, then freed generically by the core.

## `sources/bpf-next/drivers/staging/media/meson/vdec/vdec_1.c`
- Purpose: hardware-block backend for the legacy `VDEC_1` engine used by MPEG/H.264-class codecs. It powers the block on/off, configures VIFIFO, loads microcode, optionally hands extra firmware bytes to the codec backend, and enables the firmware CPU/mailbox.
- Important symbols/config: AO power/isolation bits (`GEN_PWR_VDEC_1*`), `MC_SIZE` firmware DMA size, `vdec_1_load_firmware()`, `vdec_1_stbuf_power_up()`, and exported `vdec_1_ops`.
- Dependencies/integration: consumes clocks, AO syscon/regmap, DOS registers, and per-codec `load_extended_firmware()` / `start()` hooks.
- Risks: `vdec_1_load_firmware()` collapses all firmware request failures to `-EINVAL`, losing error detail. `mc_addr`/`mc_addr_map` are function-static even though they are used like locals. Firmware DMA wait is a busy poll with a fixed countdown.
- Study notes: this is the bridge between generic session setup and firmware-specific codec startup; most codec logic starts only after `vdec_1` has loaded and launched the microcode.

## `sources/bpf-next/drivers/staging/media/meson/vdec/vdec_1.h`
- Purpose: declaration header for the legacy VDEC_1 hardware backend.
- Important symbols: exports `vdec_1_ops`.
- Integration role: format/platform tables select this hardware backend for supported codecs.
- Study notes: no extra state beyond the ops table.

## `sources/bpf-next/drivers/staging/media/meson/vdec/vdec_helpers.c`
- Purpose: shared helpers for register access, AM21C compressed-buffer sizing, Meson canvas programming, timestamp bookkeeping, decoded-buffer completion, aspect-ratio calculation, source-change signaling, and fatal-session abort.
- Important symbols/config: `amvdec_read/write_*`, `amvdec_am21c_*`, `amvdec_set_canvases()`, `amvdec_add_ts()/remove_ts()`, `amvdec_dst_buf_done[_offset/_idx]()`, `amvdec_src_change()`, `amvdec_abort()`.
- Dependencies/integration: used by essentially every codec/core file. It bridges hardware buffer indices/offsets back to vb2 buffers and V4L2 events.
- Risks: `allow_drop` parameter in `amvdec_dst_buf_done_offset()` is unused. Canvas allocation has no rollback on partial failure inside `amvdec_set_canvases()`. Timestamp/offset matching is heuristic and can discard old unmatched entries after 32 checks.
- Study notes: `amvdec_src_change()` is central to resolution-change behavior: it either resumes in-place if the capture queue already fits, or flips the session into `STATUS_NEEDS_RESUME` and emits `V4L2_EVENT_SOURCE_CHANGE`.

## `sources/bpf-next/drivers/staging/media/meson/vdec/vdec_helpers.h`
- Purpose: public helper declarations for the Meson decoder stack.
- Important symbols: canvas setup, DOS/parser register accessors, AM21C size helpers, decoded-buffer completion helpers, timestamp helpers, PAR/DAR conversion, source-change notification, and abort.
- Integration role: shared utility surface used by core/hardware/codec code.
- Study notes: this header defines the reusable “host-side firmware protocol” primitives for the rest of the stack.
