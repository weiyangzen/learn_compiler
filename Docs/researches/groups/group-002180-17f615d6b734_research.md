## `sources/bpf-next/drivers/media/platform/amphion/vdec.c`
- Purpose: V4L2 mem2mem decoder frontend for Amphion; owns format negotiation, decoder controls, buffer lifecycle, drain/EOS handling, dynamic resolution change, and frame-store bookkeeping on top of firmware session APIs.
- Important symbols/config: `vdec_t` is the per-instance state hub; `vdec_formats[]` defines supported coded/raw formats and sibling planar layouts; `vdec_inst_ops` wires decoder behavior into generic instance management; frame-store logic centers on `vdec_attach_frame_store()`, `vdec_response_frame()`, `vdec_release_curr_frame_store()`, and `req_frame_count`/`seq_tag`.
- Dependencies/integration: tightly coupled to V4L2 m2m/vb2 APIs, `vpu_session_*` command transport, RPC-fed events (`VPU_MSG_ID_*`), helper format/plane sizing utilities, and firmware-provided `vpu_dec_codec_info`/`vpu_dec_pic_info`.
- Risks/study notes: state machine is subtle (`SEEK`, `DRAIN`, typoed `DYAMIC_RESOLUTION_CHANGE`); slot reuse and `curr`/`pend` transitions can race with userspace buffer churn; EOS and source-change behavior depends on empty done-lists and `last_buffer_dequeued`; forced abnormal frame responses on `seq_tag` changes are worth tracing when debugging renegotiation bugs.

## `sources/bpf-next/drivers/media/platform/amphion/venc.c`
- Purpose: V4L2 mem2mem encoder frontend; manages encode controls, crop/frame-rate negotiation, memory-resource setup, encoded-frame delivery, EOS/drain, and source/capture queue enablement.
- Important symbols/config: `venc_t` carries encode params plus transient state (`input_ready`, `bitrate_change`, `frames`, `enable`, `stopped`); `venc_formats[]` exposes NV12/NV12M input and H.264 output; `venc_ctrl_init()` defines the H.264/RC/VUI control surface; `venc_request_mem_resource()` maps firmware memory requests into DMA allocations.
- Dependencies/integration: uses V4L2 m2m/vb2, generic session commands, stream-buffer helpers, and firmware callbacks through `get_one_frame`/`input_done`/`stop_done`; capture-side payload extraction assumes accessible stream buffer memory.
- Risks/study notes: `venc_g_parm()`/`venc_s_parm()` operate on `parm.capture` even for output types, matching mem2mem conventions but easy to misread; stop waits on `venc->wq` and marks hangs; capture delivery strips leading bytes for start-code cleanup, so output payload may differ from raw firmware frame size.

## `sources/bpf-next/drivers/media/platform/amphion/vpu.h`
- Purpose: central public header for device/core/instance structures, codec and buffer states, per-instance ops, and top-level helpers/macros.
- Important symbols/config: `vpu_dev`, `vpu_core`, `vpu_inst`, `vpu_inst_ops`, `vpu_format`, `vpu_buffer`, `vpu_vb2_buffer`, `enum vpu_codec_state`, and `call_vop`/`call_void_vop`; timeout constants and `VPU_MSG_BUFFER_SIZE` shape runtime behavior.
- Dependencies/integration: sits between platform/core code, mem2mem instances, mailbox/RPC layers, and debugfs; includes V4L2, mailbox, and kfifo types directly.
- Risks/study notes: `VPU_CORE_TYPE_DEC = 0x10` means type is used both as enum and bit-like discriminator; many modules assume `inst->priv` holds codec-specific state matching `type`; the typoed state name `DYAMIC` is ABI-internal but pervasive.

## `sources/bpf-next/drivers/media/platform/amphion/vpu_cmds.c`
- Purpose: queues, serializes, sends, and synchronizes firmware commands per instance, including timeout handling and pending-command tracking.
- Important symbols/config: `vpu_cmd_requests[]` maps blocking commands to expected responses; `vpu_request_cmd()` enqueues, `vpu_process_cmd_request()` pushes, `vpu_response_cmd()` clears pending work, and `sync_session_response()` implements wait/timeout/hang marking.
- Dependencies/integration: depends on RPC pack/send hooks, mailbox command trigger (`COMMAND`), per-core `cmd_lock`, instance `cmd_q`/`pending`, and message path calling `vpu_response_cmd()` on both unhandled and handled phases.
- Risks/study notes: response matching requires both response ID and handled phase; timeout recovery force-clears pending state and sets `hang_mask`; `CONFIGURE_CODEC`/`START` have a firmware wakeup workaround via `NOOP`, so boot/bringup bugs often show here first.

## `sources/bpf-next/drivers/media/platform/amphion/vpu_cmds.h`
- Purpose: declares session/core command helpers exported from `vpu_cmds.c`.
- Important symbols/config: public API is narrowly scoped around lifecycle (`configure/start/stop/abort/rst_buf`), buffer/timestamp operations, parameter updates, debug/snapshot/reset, and response/request cleanup.
- Dependencies/integration: consumed by codec frontends, core power-management paths, debugfs, and message handling.
- Risks/study notes: header mirrors transport-level API, not V4L2 semantics; callers must already hold/own valid `vpu_inst` or `vpu_core` state.

## `sources/bpf-next/drivers/media/platform/amphion/vpu_codec.h`
- Purpose: shared codec parameter structs exchanged between frontend logic and RPC/interface layers.
- Important symbols/config: `vpu_encode_params` covers formats, geometry, crop, GOP/RC/QP, SAR, and color metadata; `vpu_decode_params` carries codec/output format, display-delay flags, frame-count/end-flag, and user-data buffer info.
- Dependencies/integration: populated by `venc.c`/`vdec.c`, consumed by encoder/decoder-specific RPC backends through `vpu_iface_set_*_params`.
- Risks/study notes: this is effectively a firmware-facing ABI; field ordering/types matter, and decoder `udata.base` is `u32`, so address-width assumptions are implicit.

## `sources/bpf-next/drivers/media/platform/amphion/vpu_color.c`
- Purpose: converts between firmware/internal color enums and V4L2 colorspace/xfer/matrix/quantization values.
- Important symbols/config: lookup tables `colorprimaries`, `colortransfers`, `colormatrixcoefs`; helpers `*_v2i` and `*_i2v`; full-range conversion is booleanized.
- Dependencies/integration: used by decode message unpacking and format reporting/control propagation.
- Risks/study notes: unsupported table entries map to `0`/`LAST`, so unknown firmware values silently degrade; only quantization uses direct boolean conversion rather than table lookup.

## `sources/bpf-next/drivers/media/platform/amphion/vpu_core.c`
- Purpose: manages VPU core devices: firmware/rpc memory setup, boot/restore/shutdown, instance allocation, PM/runtime suspend-resume, and core registration under the parent VPU device.
- Important symbols/config: firmware loaders (`vpu_core_load_firmware`, `vpu_core_boot`, `vpu_core_restore`), DMA helpers, instance registration (`vpu_inst_register`/`unregister`), DT parsing of reserved memory, and static core resource descriptors `imx8q_enc`/`imx8q_dec`.
- Dependencies/integration: glues platform resources, mailbox setup, RPC iface init, media child instances, debugfs, PM runtime, and child `amphion-vpu-core` platform devices.
- Risks/study notes: reserved-memory layout is strict (`fw`, `rpc`, `log`, `act` carved from DT regions); hang recovery happens during instance unregister when no instances remain; core selection is load-based but can revive powered-off cores on demand.

## `sources/bpf-next/drivers/media/platform/amphion/vpu_core.h`
- Purpose: small exported surface for core register access, DMA helpers, instance lookup, and state updates.
- Important symbols/config: `csr_readl/writel`, `vpu_alloc_dma`, `vpu_free_dma`, `vpu_core_find_instance`, `vpu_core_set_state`.
- Dependencies/integration: used by SoC-specific bringup, RPC backends, message paths, and debug code.
- Risks/study notes: intentionally narrow; most higher-level core logic stays private to `vpu_core.c`.

## `sources/bpf-next/drivers/media/platform/amphion/vpu_dbg.c`
- Purpose: debugfs reporting and control for instances, cores, and firmware log ring buffers.
- Important symbols/config: seqfile producers `vpu_dbg_instance`, `vpu_dbg_core`, `vpu_dbg_fwlog`; file creators/removers for `instance.*`, `core.*`, `fwlog.*`; write handlers trigger `vpu_session_debug()` or core reset.
- Dependencies/integration: depends on V4L2 queue state, buffer-state helpers, per-instance debug callbacks, command flow ring, and RPC shared-memory descriptors.
- Risks/study notes: read paths inspect live queues and core state with limited synchronization beyond selected locks; firmware log consumption advances firmware-owned read pointer, so reads are destructive from a diagnostics perspective.

## `sources/bpf-next/drivers/media/platform/amphion/vpu_defs.h`
- Purpose: shared command/message IDs, memory-resource enums, start-code enums, and firmware-facing payload structs/constants.
- Important symbols/config: `VPU_CMD_ID_*`, `VPU_MSG_ID_*`, `MEM_RES_*`, `SCODE_*`, `vpu_enc_pic_info`, `vpu_dec_codec_info`, `vpu_dec_pic_info`, `vpu_fs_info`, bitrate defaults.
- Dependencies/integration: foundational ABI header used by frontends, RPC pack/unpack code, and message dispatch.
- Risks/study notes: these IDs are transport ABI, so renumbering is not local; decoder codec-info packs many firmware fields including constraint bits and plane sizes.

## `sources/bpf-next/drivers/media/platform/amphion/vpu_drv.c`
- Purpose: top-level parent platform driver that registers the V4L2/media device, encoder/decoder functions, debugfs root, and spawns child core devices.
- Important symbols/config: `vpu_dev_get/put`, encoder/decoder ref helpers, `vpu_probe`/`vpu_remove`, SoC resource tables `imx8qxp_res` and `imx8qm_res`, module param `debug`.
- Dependencies/integration: ties SoC setup/reset callbacks (`vpu_imx8q_*`) to the generic device, then delegates core probing via `of_platform_populate`.
- Risks/study notes: function registration order matters for cleanup paths; debugfs root is global under `amphion_vpu`; runtime PM is enabled on the parent independently from child core PM.

## `sources/bpf-next/drivers/media/platform/amphion/vpu_helpers.c`
- Purpose: common utility layer for format discovery, dimension clamping, plane-size calculation, circular stream-buffer access, volatile controls, start-code scanning, ID-name mapping, and codec profile/level translation.
- Important symbols/config: sibling-format helpers, `vpu_helper_get_plane_size()`, stream-buffer copy/memset/free-space helpers, `vpu_helper_find_startcode()`, `vpu_id_name()`, `vpu_codec_state_name()`, H.264/HEVC profile/level mappers.
- Dependencies/integration: widely used by encoder, decoder, debugfs, and Malone RPC backend.
- Risks/study notes: `vpu_helper_read_byte()` indexes by `pos % length` rather than `(pos - phys)`, so callers assume compatible address ranges; only H.264 start-code stripping is implemented here; `find_in_array_u8` returns `0` on miss, which is also a valid mapped index in some tables.

## `sources/bpf-next/drivers/media/platform/amphion/vpu_helpers.h`
- Purpose: exports helper APIs and a few inline stream-buffer primitives.
- Important symbols/config: `struct vpu_pair`, format/plane/stream-buffer helpers, color conversion APIs, profile/level translators, and inline `vpu_helper_step_walk()`/`vpu_helper_read_byte()`.
- Dependencies/integration: shared across frontends and RPC backends.
- Risks/study notes: header exposes KMP search prototypes not implemented in the visible subset, so that functionality lives elsewhere or is incomplete in this slice.

## `sources/bpf-next/drivers/media/platform/amphion/vpu_imx8q.c`
- Purpose: i.MX8Q-family hardware bringup/reset/power-state logic plus firmware system-config population and optional fuse-based capability gating.
- Important symbols/config: `vpu_imx8q_setup*`, `vpu_imx8q_reset*`, `vpu_imx8q_set_system_cfg_common()`, `vpu_imx8q_boot_core()`, `vpu_imx8q_check_memory_region()`, and `vpu_imx8q_check_codec/fmt()`.
- Dependencies/integration: used by parent driver resource tables, core boot path, and both Windsor/Malone RPC backends for system-address config and feature filtering.
- Risks/study notes: encoder setup/reset are near-noops here while decoder programming is explicit; fuse checks are conditional on `CONFIG_IMX_SCU`; memory-region validation is hardcoded to address windows relative to boot base.

## `sources/bpf-next/drivers/media/platform/amphion/vpu_imx8q.h`
- Purpose: register/offset definitions and the firmware-visible `vpu_rpc_system_config` layout for i.MX8Q integration.
- Important symbols/config: SCB/MFD/cache base constants, IRQ pin constants, media-IP dimension constants, and prototypes for setup/reset/boot/feature checks.
- Dependencies/integration: consumed by SoC glue and both RPC backends when laying out firmware shared configuration.
- Risks/study notes: constants are hardware ABI; `vpu_rpc_system_config` is large and field order-sensitive for firmware consumption.

## `sources/bpf-next/drivers/media/platform/amphion/vpu_malone.c`
- Purpose: decoder-specific RPC backend for the Malone firmware: shared-memory layout, stream-buffer programming, format gating/remapping, decode-parameter marshaling, command/message translation, decode-event unpacking, and coded-stream/start-code munging.
- Important symbols/config: `malone_iface` and `vpu_dec_ctrl` define shared memory; `fmt_mappings[]` maps V4L2 codecs to Malone enums; `vpu_malone_set_decode_params()`, `vpu_malone_pack_cmd()`, `vpu_malone_unpack_msg_data()`, `vpu_malone_input_frame()` are the core interface; module param `low_latency` changes per-frame padding behavior.
- Dependencies/integration: plugged into decoder side of `vpu_rpc.c`; depends on i.MX8Q system-config helpers, stream-buffer helpers, color converters, and session timestamp commands.
- Risks/study notes: many codec-specific hacks live here (VC1/VP8/SPK synthetic headers, EOS/abort padding, HEVC display-delay firmware-version gate); frame-mode vs non-frame-mode input materially changes bitstream framing; format enablement for RV codecs is toggled dynamically from firmware version bits.

## `sources/bpf-next/drivers/media/platform/amphion/vpu_malone.h`
- Purpose: declaration surface for Malone decoder backend operations.
- Important symbols/config: exports shared-memory init, buffer config, parameter set/update, command pack/unpack, scode insertion, frame input, readiness checks, and format enable/check helpers.
- Dependencies/integration: consumed through generic RPC iface dispatch.
- Risks/study notes: this is an internal backend contract; most callers should reach it only via `vpu_iface_ops`.

## `sources/bpf-next/drivers/media/platform/amphion/vpu_mbox.c`
- Purpose: mailbox transport wrapper for core TX/RX channels and IRQ ingress.
- Important symbols/config: per-core channels `tx0`, `tx1`, `rx`; `vpu_mbox_rx_callback()` forwards IRQ values to `vpu_isr()`; `vpu_mbox_send_type()` and `vpu_mbox_send_msg()` implement the two-step signaling pattern.
- Dependencies/integration: used by core runtime PM and command/message transport.
- Risks/study notes: channel allocation is name-based and all-or-nothing; `tx_type` is blocking while `tx_data` is async, so ordering relies on mailbox framework behavior and explicit command-buffer barriers elsewhere.

## `sources/bpf-next/drivers/media/platform/amphion/vpu_mbox.h`
- Purpose: mailbox helper declarations.
- Important symbols/config: init/request/free/send APIs only.
- Dependencies/integration: included by core, command, and message code.
- Risks/study notes: intentionally thin wrapper over Linux mailbox APIs.

## `sources/bpf-next/drivers/media/platform/amphion/vpu_msgs.c`
- Purpose: firmware message ingest and dispatch pipeline from core IRQ/kfifo level down to per-instance workqueues and codec callbacks.
- Important symbols/config: `handlers[]` maps canonical `VPU_MSG_ID_*` to handler functions; `vpu_handle_msg()` reads RPC messages and routes by instance index; `vpu_inst_run_work()` drains instance-local FIFOs; `vpu_isr()` and `vpu_isr_thread()` bridge mailbox IRQ codes to work processing.
- Dependencies/integration: depends on RPC receive/convert/unpack hooks, `vpu_response_cmd()` two-phase acknowledgements, instance ops (`buf_done`, `event_notify`, `get_one_frame`, `mem_request`, etc.), and V4L2 error signaling.
- Risks/study notes: message completion is split into unhandled (`handled=0`) at core routing time and handled (`handled=1`) after callback execution; unsupported/error string payloads are explicitly NUL-terminated in-place before logging.

## `sources/bpf-next/drivers/media/platform/amphion/vpu_msgs.h`
- Purpose: declares ISR and workqueue entry points for message handling.
- Important symbols/config: `vpu_isr`, `vpu_inst_run_work`, `vpu_msg_run_work`, `vpu_msg_delayed_work`.
- Dependencies/integration: used by mailbox RX and core/instance workqueue setup.
- Risks/study notes: no policy here; behavior lives entirely in `vpu_msgs.c`.

## `sources/bpf-next/drivers/media/platform/amphion/vpu_rpc.c`
- Purpose: generic RPC façade that selects encoder/decoder backend ops, implements command/message ring-buffer I/O, and exposes backend lookup helpers for cores and instances.
- Important symbols/config: `vpu_rpc_send_cmd_buf()` and `vpu_rpc_receive_msg_buf()` implement shared-memory ring encoding; `imx8q_rpc_ops[]` binds encoder to Windsor and decoder to Malone; `vpu_core_get_iface()`/`vpu_inst_get_iface()` choose backend by platform and core type.
- Dependencies/integration: central bridge between generic command/message/core code and backend-specific firmware layouts/protocols.
- Risks/study notes: ring format packs index/num/id into one word with fixed bit widths; backend table indexes by `enum vpu_core_type`, so the non-dense `VPU_CORE_TYPE_DEC = 0x10` relies on the array being explicitly indexed, not sequentially iterated.
