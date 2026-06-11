## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vpu_buffer.h`
- Purpose: constant table and inline sizing helpers for Iris VPU internal buffers, especially codec-specific line buffers, picture buffers, metadata, and alignment rules.
- Important symbols: many codec-specific size macros (`SIZE_H264D_HW_PIC_T`, `SIZE_H265D_ARP`, `SIZE_AV1D_PROB_TABLE`, `VP9_*`), global alignment/limit macros (`DMA_ALIGNMENT`, `HFI_ALIGNMENT_4096`, `MAX_WIDTH`, `MAX_HEIGHT`), and inline calculators like `size_h264d_lb_*()` and `size_av1d_lb_*()`.
- Dependencies/integration: relies on kernel math macros/types like `ALIGN`, `DIV_ROUND_UP`, `BIT`, `max`, `u32`, and on `enum iris_buffer_type` plus `struct iris_inst` for exported sizing/count APIs consumed elsewhere in the Iris driver.
- Risks/study notes: this header duplicates several AV1-related macros verbatim (`AV1D_LCU_MAX_SIZE_PELS`, `AV1D_LCU_MIN_SIZE_PELS`, `AV1D_MAX_TILE_COLS`, some `MAX_PE_*`), which is maintenance-risky; several AV1 helpers take unused parameters; buffer math is hardware-facing, so any off-by-alignment bug propagates into DMA layout and firmware contract failures.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vpu_common.c`
- Purpose: shared Iris VPU power, boot, interrupt, and frequency-management implementation across hardware variants, with platform specialization delegated through `struct vpu_ops`.
- Important symbols: `iris_vpu_boot_firmware()`, `iris_vpu_power_on()/power_off()`, `iris_vpu_prepare_pc()`, `iris_vpu35_vpu4x_power_{on,off}_controller()`, `iris_vpu3x_vpu4x_calculate_frequency()`, and register-local defines for control/status programming.
- Dependencies/integration: depends on `iris_core`, `iris_instance`, platform data (`core->iris_platform_data`), clock/power helpers, HFI ops (`sys_pc_prep`), and register offsets from `iris_vpu_register_defines.h`; this is the central bridge between platform descriptors and runtime hardware state transitions.
- Risks/study notes: many flows ignore some poll failures and still return success on shutdown-style paths; `iris_vpu_boot_firmware()` uses a fixed retry loop with narrow error decoding; the frequency estimator mixes frame size, pipe count, and firmware cycle caps, so study it together with platform capability tables and `fw_caps` semantics.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vpu_common.h`
- Purpose: public interface for shared Iris VPU control code and the per-platform `vpu_ops` dispatch table.
- Important symbols: `struct vpu_ops` with hooks for power, boot-register programming, frequency calculation, and HW mode selection; extern declarations for `iris_vpu{2,3,33,35,4x}_ops`.
- Dependencies/integration: ties `iris_core`/`iris_inst` users to platform-specific implementations selected from `iris_platform_data`; this header is the ABI between generic Iris flow control and SoC-specific VPU backends.
- Risks/study notes: the contract is strongly order-dependent at runtime even though the header cannot enforce sequencing; when reading platform ops implementations, map each function pointer back to the shared call sites in `iris_vpu_common.c`.

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vpu_register_defines.h`
- Purpose: register base offsets, register addresses, and bit definitions for Iris VPU wrapper/CPU/AON blocks.
- Important symbols: base offsets (`CPU_BASE_OFFS`, `WRAPPER_BASE_OFFS`, `AON_BASE_OFFS`), interrupt/control registers (`WRAPPER_INTR_STATUS`, `CPU_CS_X2RPMH`, `WRAPPER_IRIS_CPU_NOC_LPI_*`), and handshake bits (`NOC_LPI_STATUS_*`, `REQ_POWER_DOWN_PREP`).
- Dependencies/integration: consumed by common power/boot/interrupt code; these macros encode the memory-mapped hardware contract that `readl()/writel()` operate against.
- Risks/study notes: this file is pure register metadata, so correctness depends entirely on matching the target hardware revision; small semantic comments on handshake bits are useful clues for the polling logic in `iris_vpu_common.c`.

## `sources/bpf-next/drivers/media/platform/qcom/venus/Kconfig`
- Purpose: build-time enablement for the Qualcomm Venus V4L2 mem2mem encoder/decoder driver.
- Important symbols/configuration: `CONFIG_VIDEO_QCOM_VENUS` is `tristate`, depends on V4L2 mem2mem, Qualcomm SMEM, `VIDEO_DEV`, ARM64/IOMMU on Qualcomm or `COMPILE_TEST`, and selects `QCOM_MDT_LOADER`, `QCOM_SCM`, `VIDEOBUF2_DMA_CONTIG`, `V4L2_MEM2MEM_DEV`.
- Dependencies/integration: expresses that the driver needs firmware loading, secure monitor hooks, and contiguous DMA-backed vb2 queues.
- Risks/study notes: selected options show the driver’s hard runtime assumptions; the ARM64/IOMMU dependency is a useful signal that firmware and buffer mapping paths are not generic.

## `sources/bpf-next/drivers/media/platform/qcom/venus/Makefile`
- Purpose: object composition for the Venus core, decoder, and encoder modules.
- Important symbols/configuration: `venus-core-objs` bundles infrastructure (`core.o`, `firmware.o`, `hfi*.o`, PM/debug/platform files), while `venus-dec-objs` and `venus-enc-objs` build session-facing codec nodes.
- Dependencies/integration: ties the HFI transport/parser/platform layers into the single `venus-core.o` aggregation used by `CONFIG_VIDEO_QCOM_VENUS`.
- Risks/study notes: file grouping is a useful architectural map; platform buffer logic currently comes from `hfi_plat_bufs_v6.o`, implying newer sizing rules are factored separately from generic helpers.

## `sources/bpf-next/drivers/media/platform/qcom/venus/core.c`
- Purpose: top-level platform driver for Venus: probe/remove/shutdown, runtime PM, firmware boot sequencing, fatal-error recovery, codec enumeration, and SoC resource-table registration.
- Important symbols: `venus_probe()`, `venus_remove()`, `venus_runtime_suspend()/resume()`, `venus_sys_error_handler()`, `venus_assign_register_offsets()`, `venus_enumerate_codecs()`, many `static const struct venus_resources ...` tables, and `venus_dt_match`.
- Dependencies/integration: orchestrates interconnects, IRQs, HFI creation, firmware init/boot, V4L2 device registration, OF dynamic child-node creation, and per-SoC resource data from `struct venus_resources`.
- Risks/study notes: this file is the driver’s control-plane hub; error recovery is substantial and resets the whole core after watchdog/system errors; SoC tables encode clock names, BW tables, firmware names, PM domains, and VPU/HFI versions, so they are critical for porting and for understanding feature gating.

## `sources/bpf-next/drivers/media/platform/qcom/venus/core.h`
- Purpose: main internal data model for the Venus driver, including core-wide resources, per-instance state, controls, buffer wrappers, and resource-table schema.
- Important symbols: `struct venus_resources`, `struct venus_core`, `struct venus_inst`, `struct venus_buffer`, control structs (`vdec_controls`, `venc_controls`), VPU/HFI version enums, and helper predicates like `IS_V4()`, `IS_IRIS2()`, `venus_caps_by_codec()`.
- Dependencies/integration: every major Venus source file includes this header; it is the shared in-memory contract between platform, PM, HFI, buffer, and V4L2 code.
- Risks/study notes: the structs are large and stateful, so concurrency matters; pay attention to lock ownership (`core->lock`, `inst->lock`, `pm_lock`, `ctx_q_lock`) and to fields mirrored from firmware state (`hfi_codec`, `fw_min_cnt`, `session_error`, `venus_ver`).

## `sources/bpf-next/drivers/media/platform/qcom/venus/dbgfs.c`
- Purpose: creates/removes a small debugfs surface for Venus runtime debugging and optional SSR fault injection.
- Important symbols: `venus_dbgfs_init()`, `venus_dbgfs_deinit()`, `fw_level` debugfs node bound to `venus_fw_debug`, and `fail_ssr` when `CONFIG_FAULT_INJECTION` is enabled.
- Dependencies/integration: plugs into driver probe/remove and exposes the global firmware debug level plus testing hooks used by ISR-thread fault injection logic.
- Risks/study notes: debugfs is optional and non-stable by design; the directory name is global (`venus`), so multiple-device behavior depends on debugfs semantics rather than per-device namespacing.

## `sources/bpf-next/drivers/media/platform/qcom/venus/dbgfs.h`
- Purpose: debugfs declarations and the inline SSR fault-injection predicate.
- Important symbols: `venus_fault_inject_ssr()` returns `should_fail(&venus_ssr_attr, 1)` under `CONFIG_FAULT_INJECTION`, otherwise always false.
- Dependencies/integration: used by the IRQ thread path to trigger synthetic subsystem-restart events during testing.
- Risks/study notes: tiny header, but it is the only visible hook that turns generic fault-injection infrastructure into Venus-specific SSR testing behavior.

## `sources/bpf-next/drivers/media/platform/qcom/venus/firmware.c`
- Purpose: firmware memory loading, secure/non-secure boot and shutdown, hardware reset sequencing, firmware version enforcement, and auxiliary firmware-device/IOMMU setup.
- Important symbols: `venus_boot()`, `venus_shutdown()`, `venus_set_hw_state()`, `venus_firmware_init()/deinit()`, `venus_firmware_check()`, `venus_firmware_cfg()`, `venus_load_fw()`, `venus_boot_no_tz()`, `venus_reset_cpu()`.
- Dependencies/integration: uses reserved memory, Qualcomm MDT loader, SCM PAS APIs, IOMMU mapping for non-TZ mode, and wrapper register programming from `hfi_venus_io.h`; this is the firmware lifecycle layer under `core.c`.
- Risks/study notes: secure and non-secure paths diverge significantly; `sys_get_prop_image_version()` elsewhere must populate `core->venus_ver` before min-version checks matter; the version parsing later relies on string formats hardcoded here and in message handling.

## `sources/bpf-next/drivers/media/platform/qcom/venus/firmware.h`
- Purpose: firmware lifecycle interface plus small suspend/resume wrappers over `venus_set_hw_state()`.
- Important symbols: declarations for init/deinit/check/cfg/boot/shutdown and inline helpers `venus_set_hw_state_suspend()` / `venus_set_hw_state_resume()`.
- Dependencies/integration: consumed by probe, PM, and recovery code; this header is the narrow public surface of `firmware.c`.
- Risks/study notes: almost all semantics are hidden in the C file, so study call ordering in `core.c` to understand when each hook is valid.

## `sources/bpf-next/drivers/media/platform/qcom/venus/helpers.c`
- Purpose: high-volume session helper layer for buffer sizing, internal/DPB buffer management, V4L2↔HFI format/profile mapping, queue submission, start/stop streaming, and decoder/encoder property setup.
- Important symbols: DPB/internal buffer alloc/free paths (`venus_helper_alloc_dpb_bufs`, `venus_helper_intbufs_alloc`), queueing (`venus_helper_vb2_buf_queue`, `session_process_buf`), sizing (`venus_helper_get_framesz*`), property setters (`venus_helper_set_*`), format selection (`venus_helper_get_out_fmts`), and timestamp metadata preservation.
- Dependencies/integration: sits between V4L2/vb2/m2m and HFI session ops; depends on `hfi_platform` for computed buffer requirements, `pm_helpers` for load scaling, and `core.h` state/format data.
- Risks/study notes: this file encodes much of the real session behavior; visible bug risk exists in `venus_helper_alloc_dpb_bufs()` where failure after `dma_alloc_attrs()` but before list insertion frees the struct without freeing DMA memory; dynamic-vs-static buffer mode behavior is version/capability dependent and worth tracing carefully.

## `sources/bpf-next/drivers/media/platform/qcom/venus/helpers.h`
- Purpose: exported helper API for Venus session/buffer/property operations.
- Important symbols: declarations spanning vb2 queue hooks, buffer requirement queries, frame-size helpers, property setters, DPB/internal buffer management, initial buffer processing, and metadata/profile helpers.
- Dependencies/integration: used by encoder/decoder instance code and possibly other Venus modules as the common “session utility” surface.
- Risks/study notes: the breadth of this header shows `helpers.c` is a major abstraction layer; when tracing behavior, group functions by lifecycle stage rather than reading alphabetically.

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi.c`
- Purpose: generic HFI control layer implementing core/session state machines, synchronous wait/completion handling, and dispatch into lower-level `struct hfi_ops`.
- Important symbols: `hfi_core_{init,deinit,suspend,resume}()`, `hfi_session_{create,init,start,stop,abort,load_res,unload_res,get_property,set_property,process_buf}()`, and `hfi_create()/destroy()/reinit()`.
- Dependencies/integration: mediates between Venus core/session objects and transport-specific HFI backend (`venus_hfi_*`); uses completions and state enums from `hfi.h` to make asynchronous firmware messaging look synchronous to higher layers.
- Risks/study notes: state validation is strict and version-aware; nearly every entry point short-circuits on `sys_error`, so fatal-error recovery behavior depends heavily on this file’s guards.

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi.h`
- Purpose: public HFI abstraction for the Venus driver: buffer/property/event structs, core/session ops, and state/event constants.
- Important symbols: `struct hfi_ops`, `struct hfi_core_ops`, `struct hfi_inst_ops`, `struct hfi_buffer_desc`, `struct hfi_frame_data`, `union hfi_get_property`, `EVT_*`, and core/session state constants (`CORE_INIT`, `INST_START`, etc.).
- Dependencies/integration: this header defines the software-side HFI ABI used by packet builders, message parsers, session helpers, and the transport backend.
- Risks/study notes: the API mixes synchronous semantics (via completions in `hfi.c`) with asynchronous callbacks (`buf_done`, `event_notify`, `flush_done`); understanding who owns each transition is essential before modifying session flow.

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_cmds.c`
- Purpose: packet-construction layer for HFI commands, including per-HFI-version property packetization differences.
- Important symbols: generic builders (`pkt_sys_*`, `pkt_session_cmd`, `pkt_session_{init,etb,ftb,flush,get_property,set_property}`), version switch `pkt_set_version()`, and specialized per-version helpers `pkt_session_set_property_{1x,3xx,4xx,6xx}()`.
- Dependencies/integration: consumes HFI constants/structs from `hfi_helper.h` and emits binary packet layouts defined in `hfi_cmds.h`; called by the lower transport layer when sending commands to firmware.
- Risks/study notes: this file is highly ABI-sensitive; size arithmetic over flexible-array packets is easy to get wrong, and many properties are version-gated or unsupported, so behavior changes materially across firmware generations.

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_cmds.h`
- Purpose: HFI command IDs and the on-wire C struct layouts used to serialize command packets.
- Important symbols: command IDs (`HFI_CMD_*`) and packet structs such as `hfi_sys_init_pkt`, `hfi_session_set_property_pkt`, `hfi_session_fill_buffer_pkt`, `hfi_session_release_buffer_pkt`, and `hfi_sfr`.
- Dependencies/integration: shared contract between packet-building code and the firmware transport; `hfi_cmds.c` fills these layouts directly.
- Risks/study notes: flexible-array fields and packet-size fields are central; this header should be read alongside the builders to verify exact binary framing.

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_helper.h`
- Purpose: master HFI protocol definition header: property IDs, event/error codes, codec/profile/format enums, packet payload structs, and version-sensitive helpers.
- Important symbols: vast constant space for `HFI_PROPERTY_*`, `HFI_VIDEO_CODEC_*`, `HFI_COLOR_FORMAT_*`, buffer types/modes, profile/level enums, `struct hfi_buffer_requirements`, and inline accessors like `hfi_bufreq_get_count_min()` that normalize layout differences across HFI versions.
- Dependencies/integration: nearly every Venus/HFI source depends on this header; it is effectively the firmware protocol schema plus compatibility shims.
- Risks/study notes: this is the key reference for decoding packet/property meaning; note explicitly version-specific quirks such as 4XX `hfi_buffer_requirements` field reinterpretation, which higher layers already compensate for.

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_msgs.c`
- Purpose: HFI message decode/dispatch layer that maps firmware response packets into core/session state updates, completions, and higher-level callbacks.
- Important symbols: event handlers (`event_seq_changed`, `event_session_error`, `event_release_buffer_ref`), done handlers (`hfi_sys_init_done`, `hfi_session_ftb_done`, etc.), the `handlers[]` dispatch table, and `hfi_process_msg_packet()`.
- Dependencies/integration: depends on packet/message layout headers, `hfi_parser()`, `core->core_ops`, and `inst->ops`; this is the receive-side mirror of `hfi_cmds.c` plus part of driver recovery/version reporting.
- Risks/study notes: parsing is packet-size sensitive and version-aware; `sys_get_prop_image_version()` treats any nonzero `sscanf()` match count as success, so partial matches could silently populate incomplete version data; buffer-done handling also translates HFI flags/picture type into V4L2 buffer flags, making it central to userspace-visible behavior.
