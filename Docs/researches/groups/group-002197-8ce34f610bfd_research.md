## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_buffer.c`
- Purpose: buffer sizing plus lifecycle for user/internal buffers. It computes raw/bitstream sizes, allocates DMA-backed internal buffers, queues/releases them through `hfi_ops`, and completes VB2 buffers back to V4L2 mem2mem.
- Important symbols/config: alignment constants (`Y_STRIDE_ALIGN`, `META_*`, `PIXELS_4K`), format-specific sizers `iris_yuv_buffer_size_nv12()` and `iris_yuv_buffer_size_qc08c()`, stream-dependent sizing in `iris_get_buffer_size()`, and buffer state bits (`BUF_ATTR_*`) enforced across create/queue/release/destroy paths.
- Dependencies/integration: driven by `iris_inst` formats/state, platform tables in `iris_platform_data` (`*_int_buf_tbl`, `get_vpu_buffer_size()`), firmware hooks in `iris_hfi_command_ops`, VB2/V4L2 m2m helpers, and power scaling via `iris_scale_power()`.
- Risks/study notes: size math is hardware-contract heavy and easy to regress if width/height/scanline rules change; queueing uses attribute flags as the state machine, so missed flag updates can leak or double-complete buffers; decoder DPB buffers are intentionally deferred until `IRIS_INST_STREAMING`; timestamp metadata restore uses a ring (`inst->tss`) and falls back to `metadata_idx`, so reordering behavior is worth tracing with `iris_set_ts_metadata()` / `iris_get_ts_metadata()`.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_buffer.h`
- Purpose: declares the driver-side buffer model and buffer API used by queueing, HFI command paths, and instance code.
- Important symbols/config: `enum iris_buffer_type` defines public/internal buffer classes; `enum iris_buffer_attributes` is the per-buffer state machine; `struct iris_buffer` embeds `struct vb2_v4l2_buffer` and DMA metadata; `to_iris_buffer()` is the core bridge from VB2 objects to driver buffers.
- Dependencies/integration: includes VB2/V4L2 headers and forward-declares `struct iris_inst`; function prototypes line up with `iris_buffer.c` and are consumed by common/HFI/instance code.
- Risks/study notes: `attr` is typed as an enum but used as a bitmask container; callers must treat it as flags, not a single enum value.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_common.c`
- Purpose: common per-instance helpers for translating VB2 buffers into `iris_buffer`, storing timestamp metadata, and orchestrating streamon/streamoff state transitions.
- Important symbols/config: `iris_vb2_buffer_to_driver()` copies plane-0 metadata into driver state; `iris_process_streamon_input()` / `iris_process_streamon_output()` coordinate power scaling, HFI start/pause/resume, stage/pipe programming, and instance sub-state updates; `iris_session_streamoff()` stops a plane and flushes deferred buffers.
- Dependencies/integration: depends on `iris_hfi_command_ops`, instance state/sub-state mutators, power management, and internal-buffer helpers from `iris_buffer.c`.
- Risks/study notes: streamon output has the densest control flow because it mixes DRC, drain, and first-IPSC recovery; `iris_flush_deferred_buffers()` force-completes deferred userspace buffers with zero payload, so callers rely on sub-state correctness to avoid dropping valid work.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_common.h`
- Purpose: exports the shared instance helpers used outside this compilation unit.
- Important symbols/config: prototypes for VB2 translation, timestamp metadata capture, streamon handlers, and plane streamoff.
- Dependencies/integration: minimal surface tying instance code to buffer/common flow.
- Risks/study notes: no local types included here; consumers must already have VB2/V4L2 and instance-related definitions in scope.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_core.c`
- Purpose: top-level core bring-up/tear-down around queue memory, power, firmware load/boot, and HFI system init.
- Important symbols/config: `iris_core_init()` serializes core state transitions and unwinds in strict reverse order; `iris_wait_for_system_response()` waits on `core_init_done` using `hw_response_timeout`; `iris_core_deinit()` resumes runtime PM before shutdown.
- Dependencies/integration: uses runtime PM, firmware ops, VPU power/boot helpers, queue setup, and `iris_hfi_core_init()`.
- Risks/study notes: `core->state` gates nearly everything; failed init resets state to `IRIS_CORE_DEINIT`, while timeout flips to `IRIS_CORE_ERROR`, so later callers must distinguish recoverable from terminal paths.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_core.h`
- Purpose: defines the global driver core object shared by all sessions and HFI generations.
- Important symbols/config: `enum domain_type` (`ENCODER`, `DECODER`), `struct icc_info`, and especially `struct iris_core`, which aggregates device handles, power resources, queue memory, HFI ops, response state, and per-domain capability arrays.
- Dependencies/integration: pulls in HFI, platform, resource, and state headers; `inst_fw_caps_dec` / `inst_fw_caps_enc` are populated by control initialization and then copied into instances.
- Risks/study notes: `struct iris_core` mixes device-lifetime state, firmware protocol state, and per-session bookkeeping lists, so lock discipline around `core->lock` matters for most control paths.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_ctrls.c`
- Purpose: maps V4L2 controls to firmware capability slots and emits HFI property writes for encoder/decoder session configuration.
- Important symbols/config: `iris_get_cap_id()` / `iris_get_v4l2_id()` form the bidirectional control map; `iris_ctrls_init()` instantiates controls from platform capability arrays; setters like `iris_set_bitrate_mode_gen1/gen2()`, `iris_set_min_qp()`, `iris_set_rotation()`, and `iris_set_ir_period()` encode driver policy into HFI payloads.
- Dependencies/integration: depends on `inst->fw_caps[]`, platform-populated `set` callbacks, V4L2 ctrl core, HFI command ops, and codec/domain selection in `iris_inst`.
- Risks/study notes: dynamic-control handling is enforced in `iris_op_s_ctrl()` by `CAP_FLAG_DYNAMIC_ALLOWED`; several setters mutate stored capability values (`peak bitrate`, `entropy mode`) before programming firmware, so debugging should inspect both control input and resulting `fw_caps`; `iris_set_properties()` ignores setter return values inside the loop, which may hide per-property failures if callers do not validate effects elsewhere.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_ctrls.h`
- Purpose: exports control/capability initialization and all HFI property setter entry points.
- Important symbols/config: function families separate generic scalar setters from specialized codec/profile/rate-control/QP setters.
- Dependencies/integration: centered on `enum platform_inst_fw_cap_type` from platform data and `iris_inst`.
- Risks/study notes: header exposes many low-level setters directly, so call ordering is imposed by callers/platform tables rather than by this API surface.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_firmware.c`
- Purpose: loads Qualcomm MDT firmware into reserved memory, authenticates/resets the PAS, applies TZ content-protection ranges, and supports shutdown/remote-state toggling.
- Important symbols/config: `iris_load_fw_to_memory()` uses reserved-memory region `0`, `request_firmware()`, `qcom_mdt_get_size()`, `memremap()`, and `qcom_mdt_load()`; `iris_fw_load()` falls back from DT `firmware-name` to platform `fwname`.
- Dependencies/integration: tightly coupled to DT reserved memory, Qualcomm SCM/MDT APIs, and platform data fields like `pas_id` and `tz_cp_config_data`.
- Risks/study notes: load failure returns `-ENOMEM` even after non-memory errors in `iris_fw_load()`, which compresses error detail; security/protection sequencing matters because PAS auth happens before per-range `qcom_scm_mem_protect_video_var()` calls.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_firmware.h`
- Purpose: small firmware-control API for core init/resume/suspend code.
- Important symbols/config: `iris_fw_load()`, `iris_fw_unload()`, `iris_set_hw_state()`.
- Dependencies/integration: consumed by core and HFI power-collapse paths.
- Risks/study notes: none beyond keeping lifecycle ordering consistent with `iris_core.c` / `iris_hfi_common.c`.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_common.c`
- Purpose: HFI-generation-neutral helpers for colorspace translation, core init command sequencing, IRQ handling, and runtime PM suspend/resume around firmware power collapse.
- Important symbols/config: `iris_hfi_get_v4l2_*()` translators, `iris_hfi_core_init()` (`sys_init` -> `sys_image_version` -> `sys_interframe_powercollapse`), threaded IRQ pair `iris_hfi_isr()` / `iris_hfi_isr_handler()`, and PM hooks `iris_hfi_pm_suspend()` / `iris_hfi_pm_resume()`.
- Dependencies/integration: uses VPU interrupt/watchdog/power helpers plus firmware remote-state control.
- Risks/study notes: the primaries mapping for `V4L2_COLORSPACE_DCI_P3` is reversed-looking in `iris_hfi_get_v4l2_color_primaries()` and worth double-checking against the gen2 encoder-side mapping; PM resume returns `-EBUSY` for any failure, hiding underlying cause.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_common.h`
- Purpose: central HFI ABI surface shared by both protocol generations.
- Important symbols/config: packet port/payload/host-flag enums, colorspace enums, `iris_hfi_command_ops`, `iris_hfi_response_ops`, and `struct hfi_subscription_params` used heavily by gen2 PSC/property subscriptions.
- Dependencies/integration: included from core, buffer, gen1/gen2 command and response layers.
- Risks/study notes: this is the main abstraction boundary between generic instance code and protocol-specific backends; differences between gen1 and gen2 are intentionally hidden behind `hfi_ops`.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen1.h`
- Purpose: gen1-specific backend entry points.
- Important symbols/config: init hooks for command/response ops and `iris_hfi_gen1_get_instance()`.
- Dependencies/integration: lets higher layers select a protocol backend without exposing packet details.
- Risks/study notes: the instance factory returns a plain `struct iris_inst`, unlike gen2’s extended wrapper.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen1_command.c`
- Purpose: implements the older HFI command protocol: session open/start/stop/drain, property encoding, and buffer submission/release.
- Important symbols/config: `iris_hfi_gen1_buf_type_from_driver()`, packet builders like `iris_hfi_gen1_packet_session_set_property()`, buffer command split across compressed/uncompressed/internal forms, and config-param dispatch in `iris_hfi_gen1_session_set_config_params()`.
- Dependencies/integration: relies on `iris_hfi_queue_cmd_write*()`, `iris_wait_for_session_response()`, instance sub-state helpers, platform config-param arrays, and visible buffer helpers like `iris_destroy_internal_buffer()`.
- Risks/study notes: property marshalling is handwritten per HFI property and is the main ABI-risk area; `iris_hfi_gen1_session_start()` only meaningfully starts on output plane and piggybacks resource-load state; the gen1 path encodes split-mode decoder behavior explicitly (`HFI_BUFFER_OUTPUT` vs `OUTPUT2`), so format/count/size logic must match `iris_buffer.c`.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen1_defines.h`
- Purpose: wire-format constants and packet structure definitions for HFI gen1.
- Important symbols/config: command/message/property IDs, buffer flags/types, rate-control constants, and all packet structs used in gen1 command/response files.
- Dependencies/integration: this file is the ABI contract for gen1 packet layout.
- Risks/study notes: structure sizes directly drive `hdr.size` validation and queue serialization, so padding/field changes would be protocol-breaking.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen1_response.c`
- Purpose: parses gen1 firmware responses/events, updates instance format/state, and turns firmware buffer completions into VB2 completions.
- Important symbols/config: `iris_hfi_gen1_read_changed_params()` handles sequence-change payload parsing; `iris_hfi_gen1_session_etb_done()` / `ftb_done()` manage input/output dequeues; `pkt_infos[]` is the response type/size validation table; `iris_hfi_gen1_response_handler()` drains message and debug queues.
- Dependencies/integration: depends on instance lookup, V4L2 m2m buffer lists, `iris_get_buffer_size()`, colorspace helpers, source-change notifications, and state/sub-state helpers.
- Risks/study notes: sequence-change parsing walks a raw property blob and trusts `event_data2`; split-mode decoder output routing is subtle because DPB buffers come back on `stream_id == 0`; fatal session/system errors push the instance/core to error and schedule deferred recovery.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen2.h`
- Purpose: declares the gen2 protocol wrapper that extends `struct iris_inst` with packet scratch state and subscribed-property snapshots.
- Important symbols/config: `struct iris_inst_hfi_gen2` embeds `struct iris_inst`, reusable `packet` storage, booleans tracking IPSC/OPSC subscription setup, and cached `src_subcr_params` / `dst_subcr_params`.
- Dependencies/integration: `to_iris_inst_hfi_gen2()` is the cast bridge used throughout gen2 command/response code.
- Risks/study notes: because gen2 allocates a larger object and returns `&out->inst`, any code assuming `sizeof(struct iris_inst)` allocation would break.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen2_command.c`
- Purpose: implements the newer packetized HFI v2 command path, including session open/close/start/stop/pause/resume/drain, config-property programming, PSC/property subscriptions, and buffer submission/release.
- Important symbols/config: port selection helpers, config setters (`iris_hfi_gen2_set_*`), subscription flows (`subscribe_change_param`, `subscribe_property`), buffer translation via `struct iris_hfi_buffer`, and command ops table wiring.
- Dependencies/integration: depends on packet builders in `iris_hfi_gen2_packet.c`, platform config-param arrays, instance encoder geometry fields, control-derived `fw_caps`, and common HFI ops ABI.
- Risks/study notes: gen2 stores subscription snapshots and replays them to OPSC, so stale cached values can desync with actual instance state; raw/bitstream resolution and crop logic differ by domain and rotation, making encoder orientation cases worth tracing carefully; `BUF_COMV` queueing implicitly programs `HFI_PROP_COMV_BUFFER_COUNT` first.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen2_defines.h`
- Purpose: constants/enums for HFI gen2 commands, properties, errors, information codes, color/buffer/codec types, and firmware/host flags.
- Important symbols/config: `HFI_CMD_*`, `HFI_PROP_*`, `enum hfi_rate_control`, `enum hfi_buffer_type`, and firmware flag enums used by response parsing.
- Dependencies/integration: shared by gen2 packet construction and response decoding.
- Risks/study notes: the protocol is much more property-centric than gen1; numeric IDs are the ABI and must match firmware exactly.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen2_packet.c`
- Purpose: low-level gen2 packet constructor plus V4L2-to-HFI colorspace/metadata packing helpers.
- Important symbols/config: `iris_hfi_gen2_create_header()` / `create_packet()`, system packet builders (`sys_init`, image version, IFPC, PC prep), and `iris_hfi_gen2_get_color_info()` bit-packing layout.
- Dependencies/integration: consumes `core->header_id` / `packet_id`, platform UBWC config, and the reusable `packet` buffer in `struct iris_inst_hfi_gen2`.
- Risks/study notes: packet builder mutates header size and packet count incrementally, so callers must allocate enough backing space; bit-packing helpers are mirrored by decode-side unpacking in gen2 response code.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen2_packet.h`
- Purpose: defines the gen2 on-wire header, packet, and buffer structs plus packet-builder prototypes.
- Important symbols/config: `struct iris_hfi_header`, `struct iris_hfi_packet`, `struct iris_hfi_buffer`.
- Dependencies/integration: used directly for queue I/O and response validation.
- Risks/study notes: field comments document the ABI constraints, especially 4K base alignment and decoder bitstream offset rules; these comments are important for understanding `iris_hfi_gen2_get_buffer()` behavior.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen2_response.c`
- Purpose: validates and parses gen2 multi-packet responses, handles system/session errors and info packets, updates subscribed properties, and dequeues user/internal buffers.
- Important symbols/config: packet/header validators, range-dispatch tables for system/session packet classes, per-buffer handlers, source-change reconstruction from `src_subcr_params`, and debug-queue draining.
- Dependencies/integration: depends on queue reading, instance lookup, gen2 cached state in `iris_inst_hfi_gen2`, V4L2 buffer lists, colorspace helpers, and sub-state mutation helpers.
- Risks/study notes: response handling is two-pass for settings-change packets, first seeding source-change defaults then replaying packets; validation failures escalate to synthetic system error; `iris_hfi_gen2_is_valid_hfi_port()` appears to reject `HFI_PORT_NONE` even for `HFI_BUFFER_PERSIST` because the subsequent port check still requires BITSTREAM/RAW, so persistent-buffer release/return semantics deserve scrutiny.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_queue.c`
- Purpose: shared-memory ring queue implementation between host and firmware, including allocation/setup of queue tables and SFR memory.
- Important symbols/config: `iris_hfi_queue_write()` / `read()` implement wraparound packet I/O with memory barriers; `iris_hfi_queue_cmd_write()` adds runtime PM and core locking; `iris_hfi_queues_init()` allocates queue table and SFR DMA memory and seeds queue headers.
- Dependencies/integration: tied to `iris_core` queue fields, VPU interrupt raise/clear flow, and HFI response handlers consuming message/debug queues.
- Risks/study notes: queue fullness check uses byte-space math on indices stored in dwords; packet sizes larger than `IFACEQ_CORE_PKT_SIZE` are treated as bad messages and skipped to `write_idx`; all command writes require core state not being `ERROR/DEINIT`.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_queue.h`
- Purpose: shared-queue constants, memory-layout documentation, queue header/table structs, and queue API declarations.
- Important symbols/config: fixed sizing constants (`IFACEQ_MAX_PKT_SIZE`, `IFACEQ_QUEUE_SIZE`, `SFR_SIZE`), queue IDs, `struct iris_hfi_queue_header`, `struct iris_hfi_queue_table_header`, `struct iris_iface_q_info`.
- Dependencies/integration: consumed by core, queue, and HFI layers; comments explain the firmware-visible memory map.
- Risks/study notes: `IFACEQ_QUEUE_SIZE` assumes worst-case packeting across 64 buffers and 16 sessions; any firmware expectation mismatch here would break queue interoperability.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_instance.h`
- Purpose: defines the per-session state object shared across V4L2, HFI, buffer, power, and control paths.
- Important symbols/config: default dimensions, source/capture format enums, `struct iris_fmt`, and `struct iris_inst` fields covering locks, formats, crop/compose rectangles, capabilities, buffer arrays, stream state, m2m context, timestamp metadata, codec, and encoder geometry.
- Dependencies/integration: includes buffer/core/utils headers, embeds `iris_buffers[BUF_TYPE_MAX]`, and is the anchor object used by both HFI generations.
- Risks/study notes: `iris_inst` is large and stateful; understanding buffer handling requires tracking `state`, `sub_state`, `fw_caps`, `buffers`, `tss`, and encoder-specific width/height fields together.
