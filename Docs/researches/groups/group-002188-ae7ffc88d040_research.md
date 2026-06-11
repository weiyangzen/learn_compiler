## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-comp.h`
- Purpose: central MDP3 component model header; defines register-command macros, component IDs/types, per-component metadata, runtime state, and the `mdp_comp_ops` callback surface used by pipeline stages.
- Important symbols: `MM_REG_*` macros wrap CMDQ packet ops from `mtk-mdp3-cmdq.h`; `enum mtk_mdp_comp_id` is the public engine namespace; `enum mdp_comp_type` groups engines by behavior; `struct mdp_comp`, `mdp_comp_ctx`, and `mdp_comp_ops` are the key control/data abstractions.
- Dependencies/integration: relies on CMDQ packet APIs, V4L2 rectangles, and image IPI structs referenced via pointer fields; exported helpers (`mdp_comp_config`, clock on/off, ctx config) make this the bridge between SoC-specific component tables and runtime pipeline assembly.
- Risks/study notes: `MM_REG_WRITE_MASK`/`POLL_MASK` depend on `ofst##_MASK` being defined by register headers; enum order is ABI-like for internal tables (`MDP_MAX_COMP_COUNT` and `MDP_COMP_TYPE_COUNT` must stay terminal); component lifecycle details live elsewhere.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-core.c`
- Purpose: platform driver entrypoint for MDP3; probes infra devices, allocates shared state, wires SCP/VPU/CMDQ/V4L2 M2M, and handles suspend/remove paths.
- Important symbols: `mdp_of_ids` selects per-SoC `mtk_mdp_driver_data`; `__get_pdev_by_id()` resolves sibling infra nodes from `mdp_probe_infra`; `mdp_vpu_get_locked()`/`put_locked()` refcount VPU boot/register/init; `mdp_probe()` is the main resource graph constructor.
- Dependencies/integration: uses runtime PM, remoteproc/SCP, MediaTek mutex/CMDQ infrastructure, `mdp_comp_config()`, and `mdp_m2m_device_register()`; `res->start != mdp_con_res` is used to distinguish the “real” controller instance from subcomponent-compatible nodes.
- Risks/study notes: cleanup paths are dense and partially asymmetric (`mdp_remove()` only unregisters the V4L2 device; deeper teardown comes from video-device release); `mdp_mm_subsys_deploy()` assumes sequential `enum mdp_infra_id`; VPU job serialization relies on `job_count` wait logic before suspend and before CMDQ submission.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-core.h`
- Purpose: shared MDP3 driver state and platform-data declarations for core, M2M, and VPU code.
- Important symbols: `enum mdp_infra_id`, `mdp_mm_subsys_id`, `mdp_buffer_usage`, `mdp_pipe_id`; `struct mdp_platform_config` and `mtk_mdp_driver_data` hold SoC capability/config tables; `struct mdp_dev` is the global device object.
- Dependencies/integration: pulls in V4L2 M2M, MediaTek MMSYS/mutex APIs, component and VPU headers; `mdp_dev` aggregates component array, command queues, workqueues, V4L2 device nodes, and synchronization primitives shared across the subsystem.
- Risks/study notes: enum ordering is externally relied upon by deployment code and table indexing; `cmdq_clt[MDP_PP_MAX]` and `pp_used` show hard support for at most two parallel pipelines.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-m2m.c`
- Purpose: V4L2 mem2mem userspace interface for MDP3 image processing, including queue setup, format/selection control, job submission, and per-file-handle lifecycle.
- Important symbols: `mdp_m2m_device_run()` builds `img_ipi_frameparam`, asks the VPU for config, then submits CMDQ; `mdp_m2m_start_streaming()` validates scaling and initializes VPU once per context; ioctl handlers wrap format negotiation, crop/compose, and standard controls (`HFLIP`, `VFLIP`, `ROTATE`).
- Dependencies/integration: depends on helpers from `mtk-mdp3-regs.c` (`mdp_try_fmt_mplane`, crop/scale checks, src/dst config builders), VPU entrypoints, and V4L2 M2M/VB2 DMA-contig; completion of async hardware work comes back through `mdp_m2m_job_finish()`.
- Risks/study notes: pipeline is effectively single-job serialized through `job_count` waiting, even if hardware may support more; crop state is stored on the capture-side `mdp_frame`, which is non-obvious; open path seeds default formats using `def_limit` minima.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-m2m.h`
- Purpose: M2M-specific context definitions and function prototypes.
- Important symbols: `MDP_M2M_SRC/DST`, `struct mdp_m2m_ctrls`, and `struct mdp_m2m_ctx` which owns V4L2 FH, controls, M2M context, per-direction frame counters, `mdp_frameparam`, and `ctx_lock`.
- Dependencies/integration: includes core, VPU, and register-format headers because `mdp_frameparam` and queue handlers span all three layers.
- Risks/study notes: only one `curr_param` lives per file handle, so format/control mutations are shared across queued jobs for that context.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-regs.c`
- Purpose: format negotiation, crop/scale validation, color-profile mapping, and translation from V4L2/VB2 buffer state into MDP/VPU image descriptors.
- Important symbols: `mdp_try_fmt_mplane()` clamps dimensions/planes/stride/sizeimage against per-format/per-platform limits; `mdp_try_crop()` enforces aligned crop/compose rectangles; `mdp_set_src_config()`/`mdp_set_dst_config()` populate `img_input`/`img_output`; `mdp_frameparam_init()` builds a default pipeline state.
- Dependencies/integration: consumes `mtk_mdp_driver_data->format` and `def_limit`, color-code helpers from `mtk-mdp3-regs.h`, and DMA-contig addresses from VB2; this is the main normalization layer between userspace V4L2 state and firmware-facing `img_*` structs.
- Risks/study notes: `mdp_clamp_align()` contains `min = 0 ? 0 : ...`, which is effectively dead-code syntax and worth re-reading carefully; scaling checks use integer division, so edge cases near ratio thresholds may round down; contiguous-plane address synthesis assumes tightly packed trailing planes.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-regs.h`
- Purpose: shared MDP3 pixel-format, frame, crop, limit, and stream-type definitions plus inline color-code helpers.
- Important symbols: `MDP_COLOR(...)` bitfield encoding and accessor macros define the internal pixel-format ABI; `enum mdp_ycbcr_profile`, `struct mdp_format`, `mdp_limit`, `mdp_frame`, and `mdp_frameparam` shape all format/crop/stream state.
- Dependencies/integration: includes `mtk-img-ipi.h` and VB2/V4L2 types; exported helpers declared here are implemented in `regs.c` and used by M2M and likely command/VPU code.
- Risks/study notes: color enum values are effectively firmware/hardware contract data, not cosmetic constants; `mdp_frame` carries feature flags (`hdr`, `dre`, `sharpness`, `dither`) but this subset does not show where they are consumed.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-type.h`
- Purpose: packed image geometry/control structs shared with firmware or binary interfaces.
- Important symbols: global limits like `IMG_MAX_HW_INPUTS/OUTPUTS/PLANES/COMPONENTS`; packed structs `img_crop`, `img_region`, `img_offset`, `img_mux`, and `img_mmsys_ctrl`.
- Dependencies/integration: pure type header on top of `<linux/types.h>`; likely part of the ABI carried through `mtk-img-ipi.h` and CMDQ/MMSYS configuration.
- Risks/study notes: `__packed` indicates layout sensitivity across host/firmware boundaries; changing field order or widths would be ABI-breaking.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-vpu.c`
- Purpose: SCP/VPU messaging and shared-memory management for MDP3 firmware-assisted processing.
- Important symbols: `mdp_vpu_shared_mem_alloc/free()` allocate WC DMA buffers for params/work/config; three IPI handlers complete a shared completion object; `mdp_vpu_dev_init()` performs a two-step INIT handshake to learn work size then provide DMA buffers; `mdp_vpu_process()` copies frame params into shared memory and sends `SCP_IPI_MDP_FRAME`.
- Dependencies/integration: uses SCP remoteproc/IPI APIs, `mdp_dev` ownership via `container_of`, and `img_ipi_frameparam`/`img_config` ABI structs.
- Risks/study notes: deinit only sends a message; shared memory is freed later by `mdp_video_device_release`; `mdp_vpu_sendmsg()` folds all nonzero firmware statuses to `-EINVAL` except a small init-time remap; all requests serialize on one completion and one mutex.

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-vpu.h`
- Purpose: public VPU message/result and device-state declarations for MDP3.
- Important symbols: `enum mdp_ipi_result` mirrors firmware errno-like results; packed `mdp_ipi_init_msg` and `mdp_ipi_deinit_msg`; `struct mdp_vpu_dev` owns lock, SCP handle, completion, three shared DMA buffers, and last status.
- Dependencies/integration: includes `mtk-img-ipi.h` for frame/config ABI and `platform_device.h` for SCP-facing kernel types.
- Risks/study notes: fields like `work_addr` are `u32`, so the firmware-side ABI assumes 32-bit device addresses for those messages even though kernel DMA APIs use `dma_addr_t`.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/Kconfig`
- Purpose: build-time configuration for the MediaTek video codec driver family.
- Important symbols/config: `VIDEO_MEDIATEK_VCODEC` depends on V4L2 mem2mem, IOMMU, `VIDEO_DEV`, arch/test gates, and either VPU or SCP firmware path; it selects DMA-contig, mem2mem core, codec standards, and media controller support.
- Dependencies/integration: mirror-dependency lines force module/built-in parity with `VIDEO_MEDIATEK_VPU` and `MTK_SCP`; helper booleans `VIDEO_MEDIATEK_VCODEC_SCP/VPU` are auto-selected to compile the relevant backend shims.
- Risks/study notes: firmware transport choice is compile-time visible but runtime-selected by DT properties later; COMPILE_TEST branches allow partial builds without real MediaTek infrastructure.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/Makefile`
- Purpose: top-level build composition for the MediaTek vcodec subtree.
- Important symbols/config: always descends into `common/`, `encoder/`, and `decoder/` via `obj-y`.
- Dependencies/integration: assumes subdirectories gate actual objects on Kconfig internally.
- Risks/study notes: even though `encoder/` sources are not in this prompt, the build graph includes them unconditionally as subdirs.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/Makefile`
- Purpose: common-object build rules for the vcodec subsystem.
- Important symbols/config: `mtk-vcodec-common.o` aggregates interrupt/util/fw shims; backend-specific source files are added when `CONFIG_VIDEO_MEDIATEK_VCODEC_VPU` or `_SCP` is enabled; debugfs support builds a separate `mtk-vcodec-dbgfs.o`.
- Dependencies/integration: this is where the abstract firmware layer gets concretized into VPU and/or SCP backends.
- Risks/study notes: build enables both backends if both configs are on; runtime code later chooses one.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_cmn_drv.h`
- Purpose: shared vcodec core types for decoder/encoder/common code.
- Important symbols: queue roles (`enum mtk_q_type`), register-base indices (`enum mtk_hw_reg_idx`), clock/PM structs, `enum mtk_instance_state`, `enum mtk_fmt_type`, `struct mtk_video_fmt`, and `struct mtk_q_data`.
- Dependencies/integration: sits below both decoder and encoder drivers, binding V4L2 queue state to SoC register layout and PM bookkeeping.
- Risks/study notes: `enum mtk_hw_reg_idx` mixes decoder and encoder base indices in one namespace, so consumers must know which subset is valid.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_dbgfs.c`
- Purpose: decoder/encoder debugfs plumbing, with decoder-focused instance inspection commands.
- Important symbols: `mtk_vdec_dbgfs_write/read()` implement a tiny text command interface (`-help`, `-picinfo`, `-format`); instance bookkeeping uses `mtk_vcodec_dbgfs_inst` list nodes; `mtk_vcodec_dbgfs_init/deinit()` create/remove debugfs trees.
- Dependencies/integration: depends on decoder/encoder device/context structs and global debug variables from `mtk_vcodec_util.c`; exported helpers are called from open/release/probe/remove paths.
- Risks/study notes: read side allocates output size as `200 * inst_count`, which is heuristic; only decoder path has a richer file interface, encoder init mostly creates global knobs.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_dbgfs.h`
- Purpose: debugfs state definitions with `CONFIG_DEBUG_FS` stubs.
- Important symbols: `enum mtk_vdec_dbgfs_log_index`, `struct mtk_vcodec_dbgfs_inst`, and `struct mtk_vcodec_dbgfs`.
- Dependencies/integration: used by decoder device state and common debugfs implementation; no-op inline stubs avoid ifdefs in callers.
- Risks/study notes: caller code can always invoke create/remove/init/deinit, but behavior differs radically by config.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_fw.c`
- Purpose: transport-agnostic firmware wrapper dispatch layer.
- Important symbols: `mtk_vcodec_fw_select()` chooses VPU or SCP backend based on runtime type and decoder/encoder role; remaining functions are thin `fw->ops` trampolines.
- Dependencies/integration: couples decoder/encoder device structs to backend initializers from `fw_priv.h`; backend object lifetime is abstracted behind `release`.
- Risks/study notes: error reporting is intentionally thin; almost all semantics live in backend ops tables.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_fw.h`
- Purpose: public firmware abstraction API.
- Important symbols: `enum mtk_vcodec_fw_type`, `enum mtk_vcodec_fw_use`, opaque `struct mtk_vcodec_fw`, `mtk_vcodec_ipi_handler`, and the exported API for load/capability/map/IPI operations.
- Dependencies/integration: includes both SCP and legacy VPU transport headers because callers do not know backend choice up front.
- Risks/study notes: `fw_use` is part of backend init because encoder/decoder resolve the parent platform device differently.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_fw_priv.h`
- Purpose: private firmware object layout and backend hook declarations.
- Important symbols: `struct mtk_vcodec_fw` stores type, ops, owning platform device or SCP handle, and intended use; `struct mtk_vcodec_fw_ops` defines the backend contract.
- Dependencies/integration: compile-time stub initializers return `-ENODEV` when a backend is disabled, allowing `fw_select()` to stay simple.
- Risks/study notes: both public and private headers leak into decoder code, so the abstraction is not fully opaque inside the subsystem.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_fw_scp.c`
- Purpose: SCP-backed implementation of the firmware abstraction.
- Important symbols: ops table uses `rproc_boot`, `scp_get_*_hw_capa`, `scp_mapping_dm_addr`, `scp_ipi_register/send`, and `scp_put`; `mtk_vcodec_fw_scp_init()` resolves the parent device’s SCP handle and allocates the wrapper.
- Dependencies/integration: selected when DT exposes `mediatek,scp` and Kconfig builds SCP support.
- Risks/study notes: init returns `-EPROBE_DEFER` if `scp_get()` fails; log messages omit newlines and are terse; `name` argument to `ipi_register` is ignored because SCP API signature differs.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_fw_vpu.c`
- Purpose: legacy VPU-backed implementation of the firmware abstraction.
- Important symbols: ops call `vpu_load_firmware`, capability queries, DMEM mapping, and VPU IPI helpers; reset handlers mark all contexts `MTK_STATE_ABORT` on watchdog timeouts; `mtk_vcodec_fw_vpu_init()` acquires the VPU platform device and registers the watchdog callback.
- Dependencies/integration: selected when DT exposes `mediatek,vpu`; tightly coupled to older `mtk_vpu` APIs and reset IDs.
- Risks/study notes: watchdog reset handlers touch every context under `dev_ctx_lock`, so recovery is coarse-grained; `vpu_ipi_send()` ignores the abstraction’s `wait` parameter.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_intr.c`
- Purpose: common wait-for-hardware-completion helper for decoder and encoder contexts.
- Important symbols: `mtk_vcodec_wait_for_done_ctx()` extracts queue/interrupt state from either dec or enc context, waits with timeout, logs failures, then clears `int_cond/int_type`.
- Dependencies/integration: assumes decoder and encoder structs share the first-field layout needed by the casts performed here.
- Risks/study notes: it derives instance type via `*((int *)priv)`, so struct layout compatibility with `enum mtk_instance_type type` at offset 0 is an implicit contract.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_intr.h`
- Purpose: declaration of interrupt wait helper and the common interrupt-received reason bit.
- Important symbols: `MTK_INST_IRQ_RECEIVED` and `mtk_vcodec_wait_for_done_ctx()`.
- Dependencies/integration: included by decode PM/HW and likely encoder paths.
- Risks/study notes: minimal header; semantics live entirely in the implementation and context structs.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_util.c`
- Purpose: shared low-level helpers for register access, DMA memory allocation, current-context tracking, and debug globals.
- Important symbols: `mtk_vcodec_get_reg_addr()`, `mtk_vcodec_write_vdecsys()`, `mtk_vcodec_mem_alloc/free()`, `mtk_vcodec_set_curr_ctx()`, and `mtk_vcodec_get_curr_ctx()`.
- Dependencies/integration: used by decode paths and likely encoder paths; `regmap` vs direct MMIO split matches the two register layouts introduced in decoder probe.
- Risks/study notes: `mtk_vcodec_mem_alloc/free()` also depend on the “type at offset 0” layout trick; alloc uses `dma_alloc_attrs(...DMA_ATTR_ALLOC_SINGLE_PAGES)` but free uses `dma_free_coherent`, so the exact DMA API pairing is worth scrutiny.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_util.h`
- Purpose: shared utility declarations, debug macros, and small DMA buffer structs.
- Important symbols: `struct mtk_vcodec_mem`, `mtk_vcodec_fb`, logging macros (`mtk_v4l2_err/debug`, `mtk_vcodec_err/debug`), and prototypes for reg/mem/current-context helpers.
- Dependencies/integration: consumed broadly across decoder/common code; debug macro behavior changes substantially with `CONFIG_DEBUG_FS`.
- Risks/study notes: `pr_fmt` is redefined here, affecting any translation unit that includes it after other logging expectations.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/Makefile`
- Purpose: decoder-side build composition.
- Important symbols/config: `mtk-vcodec-dec.o` aggregates codec-specific backends, driver core, mem2mem layer, stateful/stateless frontends, and PM logic; `mtk-vcodec-dec-hw.o` is the subdevice hardware driver.
- Dependencies/integration: one Kconfig symbol builds both main decoder node and optional hardware-subdevice support.
- Risks/study notes: several referenced files are outside this prompt (`vdec_*` backends, message queue), so behavior here is only the integration skeleton.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec.c`
- Purpose: high-level V4L2 mem2mem decoder frontend shared by stateful and stateless modes.
- Important symbols: format discovery/selection helpers; `vidioc_decoder_cmd` split between stateful/stateless semantics; `vidioc_vdec_s_fmt()` initializes decoder instance on first OUTPUT format set and propagates stateless resolution metadata; VB2 queue ops (`queue_setup`, `buf_prepare`, `stop_streaming`) and M2M ops (`job_ready`, `job_abort`) are centralized here.
- Dependencies/integration: driven by `mtk_vcodec_dec_pdata`, which supplies control setup, worker, flush, and VB2 ops; interacts with `vdec_if_*` backend hooks for init/params/decode state.
- Risks/study notes: dynamic resolution handling differs sharply between APIs; `job_ready` blocks scheduling when `last_decoded_picinfo` differs from `picinfo`, forcing userspace to acknowledge source-change via STREAMOFF.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec.h`
- Purpose: public decoder frontend declarations and per-buffer private structure.
- Important symbols: decoder geometry limits, `struct vdec_fb`, and `struct mtk_video_dec_buf` which overlays capture-frame metadata and source-bitstream metadata on top of `v4l2_m2m_buffer`.
- Dependencies/integration: included by core/frontend/stateful/stateless/HW code; externs expose pdata variants and ioctl/M2M ops tables.
- Risks/study notes: the `union` inside `mtk_video_dec_buf` means source and capture buffer roles must stay disjoint and correctly inferred from queue type.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_drv.c`
- Purpose: platform driver for decoder main devices; owns firmware selection, register/IRQ/clock resources, V4L2 registration, context open/release, and optional child-subdevice population.
- Important symbols: `mtk_vcodec_get_reg_bases()` supports two DT register layouts (legacy direct MMIO vs syscon-backed `vdecsys`); `fops_vcodec_open()` allocates contexts, loads firmware on first open, and seeds defaults; `mtk_vcodec_probe()` ties together firmware, PM, workqueues, video device, mem2mem device, media controller, and debugfs.
- Dependencies/integration: runtime-selects firmware transport by DT property (`mediatek,vpu` or `mediatek,scp`), uses pdata from `of_match_table`, and optionally populates child hardware nodes for LAT/core architectures.
- Risks/study notes: probe/remove branching is complex due to stateful/stateless and child-device variants; `of_property_read_u32()` is used only as presence test for phandles; failure cleanup must balance both media-controller and plain-M2M cases.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_drv.h`
- Purpose: decoder-private master header describing platform data, context objects, and device state.
- Important symbols: capability bitmasks (`MTK_VDEC_FORMAT_*`, `MTK_VCODEC_INNER_RACING`, `MTK_VDEC_IS_SUPPORT_10BIT`), `struct vdec_pic_info`, `struct mtk_vcodec_dec_pdata`, `struct mtk_vcodec_dec_ctx`, and `struct mtk_vcodec_dec_dev`.
- Dependencies/integration: ties common driver types, firmware abstraction, debugfs, utility helpers, and message-queue support into one decoder-specific object model.
- Risks/study notes: many helpers assume `type` is the first field of `mtk_vcodec_dec_ctx`; device state mixes main-node and subdevice concerns, so reading code requires tracking `is_subdev_supported` carefully.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_hw.c`
- Purpose: hardware-subdevice driver for decoder LAT/core blocks in parent-node architectures.
- Important symbols: `mtk_vdec_hw_match` maps compatibles to `enum mtk_vdec_hw_id`; `mtk_vdec_hw_prob_done()` checks that all DT-present hardware pieces have probed; `mtk_vdec_hw_irq_handler()` is the per-subdevice interrupt routine; `mtk_vdec_hw_probe()` registers PM, IRQ, and misc-region MMIO then exposes the subdevice back to the main decoder device.
- Dependencies/integration: only used when `mtk_vcodec_dec_drv.c` populates child nodes; shares `VDEC_HW_SYS` base with the main device and stores the rest locally.
- Risks/study notes: readiness check scans the whole DT for compatibles rather than only child nodes of the current device, so multi-instance topologies would merit caution.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_hw.h`
- Purpose: declarations for decoder hardware-subdevice PM/IRQ state.
- Important symbols: register constants (`VDEC_HW_ACTIVE_ADDR`, `VDEC_IRQ_CFG_REG`, etc.), `IS_SUPPORT_VDEC_HW_IRQ()`, `enum mtk_vdec_hw_reg_idx`, and `struct mtk_vdec_hw_dev`.
- Dependencies/integration: used by hardware probe and decoder PM code.
- Risks/study notes: LAT_SOC intentionally has no IRQ according to `IS_SUPPORT_VDEC_HW_IRQ()`; consumers must special-case it.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_pm.c`
- Purpose: decoder power/clock/IRQ sequencing for main and child hardware blocks, plus “inner racing” register save/restore support.
- Important symbols: `mtk_vcodec_init_dec_clk()` parses `clock-names`; `mtk_vcodec_dec_enable_hardware()`/`disable_hardware()` bracket decode access with mutex, PM/clock on/off, IRQ enable/disable, and optional racing-info load/store; helper paths handle LAT0/LAT_SOC coupling.
- Dependencies/integration: called from decode backend code not shown here; uses both main-device and subdevice PM containers depending on `is_subdev_supported`.
- Risks/study notes: hardware enable locks `dec_mutex[hw_idx]` directly, so callers must pair APIs correctly; “inner racing” support persists 132 registers at `VDEC_MISC + 0x100`, an opaque hardware-specific contract.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_pm.h`
- Purpose: decoder PM API declaration header.
- Important symbols: `mtk_vcodec_init_dec_clk()`, `mtk_vcodec_dec_enable_hardware()`, `mtk_vcodec_dec_disable_hardware()`.
- Dependencies/integration: thin surface used by driver/HW/backend code.
- Risks/study notes: semantics are heavier than the header suggests because they also manage locking and IRQ state.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_stateful.c`
- Purpose: stateful-decoder-specific formats, control setup, header parsing flow, worker implementation, and resolution-change handling.
- Important symbols: fixed `mtk_video_formats[]` for H264/VP8/VP9 input and MT21C capture; `vb2ops_vdec_stateful_buf_queue()` bootstraps header parsing from initial OUTPUT buffers; `mtk_vdec_worker()` runs decode jobs and handles the special empty-flush buffer; `mtk_vdec_pic_info_update()` and `mtk_vdec_queue_res_chg_event()` manage dynamic resolution changes.
- Dependencies/integration: plugs into the common frontend through `mtk_vdec_8173_pdata`; depends heavily on `vdec_if_get_param/decode` semantics for display/free buffer draining.
- Risks/study notes: display/free-buffer management is subtle, with `used`, `queued_in_vb2`, and `queued_in_v4l2` tracking buffer ownership across driver and codec; `mtk_vdec_pic_info_update()` uses `||` when comparing width/height equality, so it suppresses update unless both dimensions changed.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_stateless.c`
- Purpose: stateless-decoder-specific controls, request API integration, dynamic format table generation from firmware capabilities, and stateless decode worker.
- Important symbols: `mtk_stateless_controls[]` enumerates per-codec request controls; `mtk_vdec_s_ctrl()` inspects SPS/frame metadata to detect 10-bit streams and switch capture formats; media request ops allocate a `mtk_vcodec_dec_request` wrapper and use manual completion; `mtk_vcodec_get_supported_formats()` fills global `mtk_video_formats`/defaults from `dec_capability`.
- Dependencies/integration: plugs into common frontend via `mtk_vdec_8183_pdata`, `mtk_lat_sig_core_pdata`, and `mtk_vdec_single_core_pdata`; interacts with `vdec_if_decode()` in request-driven mode and with common code’s media-controller registration.
- Risks/study notes: supported-format tables are global static state initialized lazily, so cross-device/platform coexistence would need care; 10-bit capture uses forced `bytesperline = buf_w * 5 / 4`; request lifetime correctness depends on the extra `kref` held around decode completion.
