## `sources/bpf-next/drivers/accel/amdxdna/aie2_pci.c`
- Purpose: main AIE2/AMD XDNA device implementation for bring-up, suspend/resume, ioctl-backed queries/state changes, firmware mailbox startup, and registration of `aie2_ops`.
- Key symbols/config: `aie2_max_col` module param caps usable columns; `npu_fw[]` selects firmware filenames; `mgmt_mbox_chann_info` describes firmware-populated SRAM mailbox metadata; `aie2_check_protocol()` gates features via `fw_feature_tbl`; `aie2_hw_start()/aie2_hw_stop()` own PCI enablement, mailbox, SMU, PSP, PM, async events, and firmware query flow.
- Dependencies/integration: calls into PSP (`aie2_psp_*`), SMU (`aie2_smu_*`), PM (`aie2_pm_*`), mailbox (`xdna_mailbox_*`), firmware messaging (`aie2_query_*`, `aie2_set_runtime_cfg`, `aie2_create_context`), hwctx code, GEM BO usage query, and DRM runtime PM wrappers in `amdxdna_pm.*`.
- Risks/study notes: startup teardown paths are complex and partially asymmetrical (`aie2_hw_start()` allocates `mgmt_chann`, but stop frees mailbox device without explicitly freeing the channel object); protocol/feature filtering depends on `bitmap_subset()` usage that merits re-check; many user copies trust caller-provided buffer sizes and mutate `args->buffer_size` in place, so ABI review should focus on size/accounting behavior.

## `sources/bpf-next/drivers/accel/amdxdna/aie2_pci.h`
- Purpose: central hardware/driver header for AIE2-family devices, defining register access helpers, device-private state, runtime config categories, firmware feature flags, and exported subsystem entry points.
- Key symbols/config: BAR/offset macros (`SMU_REG`, `SRAM_GET_ADDR`, `AIE2_SRAM_OFF`, `AIE2_MBOX_OFF`), `amdxdna_dev_hdl`, `amdxdna_dev_priv`, `aie_metadata`, `rt_config`, `dpm_clk_freq`, `aie2_fw_feature_tbl`, `AIE2_FEATURE_ON()`, and PMF metric fallback macros.
- Dependencies/integration: glues PCI device info (`amdxdna_pci_drv.h`), mailbox transport, message layer, SMU/PSP/PM implementations, hwctx/cmd paths, and per-device register tables (`npu*_regs.c`).
- Risks/study notes: `feature_mask` is an `unsigned long` but feature helpers use bitmaps/`BIT_U64`, so width assumptions need checking on 32-bit builds; PMF fallback returns `-EOPNOTSUPP` while filling sentinel values, so callers must distinguish “unsupported” from real sensor values.

## `sources/bpf-next/drivers/accel/amdxdna/aie2_pm.c`
- Purpose: device-local power policy layer translating runtime power mode and DPM decisions into firmware runtime config and hardware DPM operations.
- Key symbols/config: `aie2_pm_set_clk_gating()`, `aie2_pm_set_dpm()`, `aie2_pm_init()`, `aie2_pm_set_mode()`, and `AIE2_CLK_GATING_ENABLE/DISABLE`.
- Dependencies/integration: uses generic runtime PM lock dropping via `amdxdna_pm_resume_get_locked()`, calls per-device `hw_ops.set_dpm`, and applies firmware runtime config through `aie2_runtime_cfg()`.
- Risks/study notes: resume path reuses saved `dpm_level`/`clk_gating` only when `dev_status != AIE2_DEV_UNINIT`; `POWER_MODE_TURBO` is forbidden with active hwctxs, so scheduler/hwctx accounting correctness directly affects user-visible power mode behavior.

## `sources/bpf-next/drivers/accel/amdxdna/aie2_psp.c`
- Purpose: minimal PSP firmware loader/launcher for validating and starting NPU firmware through PSP register mailboxes.
- Key symbols/config: `psp_exec()` writes command/arg regs and polls `PSP_STATUS_READY`; `aie2_psp_start()` performs `PSP_VALIDATE` then `PSP_START`; `aie2_psp_stop()` sends `PSP_RELEASE_TMR`; `aie2m_psp_create()` allocates/aligned firmware buffer and records physical address.
- Dependencies/integration: relies on `psp_config` register mappings supplied by `aie2_init()`, uses DRM-managed allocations, and is called from `aie2_hw_start()/aie2_hw_stop()`.
- Risks/study notes: firmware buffer uses `virt_to_phys()` on a DRMM allocation with manual alignment padding; error handling collapses firmware response codes to `-EIO`, so deeper fault attribution requires register tracing.

## `sources/bpf-next/drivers/accel/amdxdna/aie2_smu.c`
- Purpose: SMU command transport and DPM programming for AIE2 devices.
- Key symbols/config: `aie2_smu_exec()` issues SMU commands and polls `SMU_RESP_REG`; `npu1_set_dpm()` directly programs MP-NPU and H clock frequencies; `npu4_set_dpm()` programs soft/hard DPM levels and derives TOPS with `NPU4_DPM_TOPS`.
- Dependencies/integration: register access comes from `aie2_pci.h` offsets populated by per-device `amdxdna_dev_priv`; lifecycle hooks are `aie2_smu_init()` and `aie2_smu_fini()`.
- Risks/study notes: `aie2_smu_fini()` unconditionally tries `set_dpm(ndev, 0)` before power-off; `npu1_set_dpm()` computes `curr_tops` with a hardcoded `1028` divisor, so performance reporting is device-specific and opaque here.

## `sources/bpf-next/drivers/accel/amdxdna/aie2_solver.c`
- Purpose: column-partition resource solver used to place hw contexts onto AIE columns and choose a default DPM level from QoS.
- Key symbols/config: `solver_node`, `partition_node`, `solver_rgroup`; `sanity_check()`, `set_dpm_level()`, `allocate_partition()`, `xrs_allocate_resource()`, `xrs_release_resource()`, `xrsm_init()`.
- Dependencies/integration: consumes `init_config`/`xrs_action_ops` from `aie2_solver.h`; `aie2_pci.c` wires callbacks so allocation creates/destroys firmware contexts and updates default DPM through `set_dft_dpm_level`.
- Risks/study notes: explicit comment says there is no internal locking; sharing policy is simplistic (`exclusive` always false); free-partition search depends on caller-provided `start_cols[]` ordering and bitmap state, so fragmentation behavior is worth testing.

## `sources/bpf-next/drivers/accel/amdxdna/aie2_solver.h`
- Purpose: public API and data model for the AIE resource solver.
- Key symbols/config: `XRS_MAX_COL`, `aie_part`, `aie_qos_cap`, `aie_qos`, `cdo_parts`, `alloc_requests`, `clk_list_info`, `xrs_action_ops`, `init_config`.
- Dependencies/integration: imported by AIE2 driver code to initialize the solver and submit/release placement requests.
- Risks/study notes: `set_dft_dpm_level` works at device-global scope, not per-request scope; caller is responsible for all locking and validity of `start_cols`/QoS semantics.

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_ctx.c`
- Purpose: generic XDNA context and command-submission layer shared under the per-device ops table.
- Key symbols/config: `amdxdna_fence`, `amdxdna_hwctx_walk()`, command BO parsers (`amdxdna_cmd_get_payload()`, `amdxdna_cmd_get_cu_idx()`), hwctx lifecycle ioctls, `amdxdna_cmd_submit()`, and `amdxdna_drm_submit_cmd_ioctl()`.
- Dependencies/integration: delegates actual hardware behavior to `dev_info->ops` for hwctx init/config/fini and command submission; uses GEM helpers for BO lookup/pinning and runtime PM wrappers around queued jobs.
- Risks/study notes: `amdxdna_cmd_get_payload()` trusts BO layout after header checks only; hwctx destruction waits on SRCU but not explicit scheduler drain here; BO pinning sets `abo->pinned = true` in submit path and relies on later cleanup/unpin correctness.

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_ctx.h`
- Purpose: common execution ABI/driver-side structures for hw contexts, ERT-like command headers, and scheduler jobs.
- Key symbols/config: opcodes/states (`ERT_START_CU`, `ERT_START_NPU`, `ERT_CMD_CHAIN`, preempt variants), payload structs (`amdxdna_cmd_start_npu`, `amdxdna_cmd_chain`, `amdxdna_cmd_preempt_data`), `amdxdna_hwctx`, `amdxdna_sched_job`, and inline command state helpers.
- Dependencies/integration: consumed by context, GEM, and device-specific execution code; command header bitfields mirror userspace-visible BO payload layout.
- Risks/study notes: flexible payload structs make ABI parsing sensitive to BO size validation; `fw_ctx_id` is a `u32` but set to `-1` during init, so callers must treat it as sentinel-by-convention.

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_error.h`
- Purpose: compact encoding scheme for AIE-critical error IDs and extra row/column location metadata.
- Key symbols/config: driver/severity/class constants, `amdxdna_error_num`, `amdxdna_error_module`, `AMDXDNA_ERROR_ENCODE()`, and `AMDXDNA_EXTRA_ERR_ENCODE()`.
- Dependencies/integration: header-only; intended for async error reporting paths not shown here.
- Risks/study notes: enums expose only a small fixed taxonomy and collapse severity/class to constants in the macro, so extensibility depends on adding new masks/macros rather than data-driven formatting.

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_gem.c`
- Purpose: GEM/BO implementation for shared BOs, device heap BOs, device-local BO views, imported dma-bufs, user-buffer dma-bufs, mmap/HMM tracking, cache sync, and BO usage accounting.
- Key symbols/config: heap alloc/free (`amdxdna_gem_heap_alloc/free`), `amdxdna_gem_vmap()`, UVA/device-address helpers, HMM notifier path, GEM object funcs for shmem vs dev BOs, BO creation ioctls, pin/unpin, and `amdxdna_drm_sync_bo_ioctl()`.
- Dependencies/integration: tightly coupled to runtime PM, IOMMU/SVA mode (`amdxdna_iommu_*`, `amdxdna_pasid_on()`), hwctx HMM invalidation callback, and imported user-buffer support from `amdxdna_ubuf.c`.
- Risks/study notes: BO type checks in some paths are subtle (`AMDXDNA_BO_DEV` piggybacks heap object mapping); HMM invalidation flips shared flags under `notifier_lock` and queues unregister work, so races around `uva` caching and imported mappings deserve scrutiny; explicit cache flush ioctl exists because device is non-coherent.

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_gem.h`
- Purpose: GEM object/type declarations and helper APIs for XDNA buffer management.
- Key symbols/config: `amdxdna_umap`, `amdxdna_mem`, `amdxdna_gem_obj`, `amdxdna_dev_bo_offset()`, `amdxdna_obj_dma_addr()`, and BO ioctl prototypes.
- Dependencies/integration: shared by ctx, GEM, IOMMU, and device-specific code.
- Risks/study notes: `amdxdna_obj_dma_addr()` switches between PASID UVA and DMA/IOVA address based on client mode, so any caller mixing these address spaces incorrectly will misprogram firmware.

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_iommu.c`
- Purpose: optional forced-IOVA mode that bypasses SVA/PASID addressing and manually maps BOs or temporary buffers into an IOMMU domain.
- Key symbols/config: `force_iova` module param, `amdxdna_iommu_map_bo/unmap_bo`, `amdxdna_iommu_alloc/free`, `amdxdna_iommu_init/fini`.
- Dependencies/integration: used by GEM open/free and message-buffer allocation paths; initialization attaches a paging domain to the device group only when `force_iova` is true.
- Risks/study notes: `amdxdna_iommu_map_bo()` checks `abo->type != AMDXDNA_BO_DEV_HEAP && abo->type != AMDXDNA_BO_SHMEM`, but this snippet defines other BO type names elsewhere, so type compatibility should be verified; mapping failures after IOVA allocation depend on correct unwind.

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_mailbox.c`
- Purpose: generic ring-buffer mailbox transport with MSI-X IRQ reception, message ID tracking, request/response dispatch, and workqueue-based RX handling.
- Key symbols/config: `mailbox_channel`, `xdna_msg_header`, `MAGIC_VAL` message IDs, `TOMBSTONE` ring-wrap marker, `xdna_mailbox_send_msg()`, `xdna_mailbox_start_channel()`, `mailbox_rx_worker()`.
- Dependencies/integration: AIE2 startup creates one mailbox device and management channel; firmware message layer above it supplies opcodes and callbacks.
- Risks/study notes: channel enters permanent `bad_state` on RX parse errors; TX path ignores the `tx_timeout` argument and uses polling loops directly; ring-buffer validation is strict and any firmware corruption disables further IRQ processing.

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_mailbox.h`
- Purpose: public mailbox transport API and resource descriptors.
- Key symbols/config: `xdna_mailbox_msg`, `xdna_mailbox_res`, `xdna_mailbox_chann_res`, channel lifecycle/send prototypes.
- Dependencies/integration: consumed by AIE2 PCI code and mailbox helper/message layers.
- Risks/study notes: comments describe message splitting as supported, but the implementation shown sends a single package and rejects oversize payloads larger than ring size.

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_mailbox_helper.c`
- Purpose: synchronous request helper wrapping mailbox send plus completion wait.
- Key symbols/config: `xdna_msg_cb()` copies response payload from MMIO and completes; `xdna_send_msg_wait()` sends then waits with fixed `RX_TIMEOUT`.
- Dependencies/integration: expected to be used by firmware RPC/message functions not shown here.
- Risks/study notes: callback treats size mismatch as `-EINVAL` and still completes; timeout handling reports `-ETIME` but does not cancel the in-flight mailbox slot.

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_mailbox_helper.h`
- Purpose: helper definitions for synchronous mailbox RPCs.
- Key symbols/config: `TX_TIMEOUT`, `RX_TIMEOUT`, `xdna_notify`, and `DECLARE_XDNA_MSG_COMMON()` macro that constructs request/response/completion scaffolding.
- Dependencies/integration: sits between typed message structs in firmware RPC code and generic mailbox transport.
- Risks/study notes: macro assumes request/response type naming conventions and that response `status` is the first meaningful status field.

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_pci_drv.c`
- Purpose: top-level PCI/DRM driver for AMD XDNA accelerators: PCI ID matching, DRM open/close, ioctl dispatch, probe/remove, runtime PM registration, firmware declarations.
- Key symbols/config: driver version `0.8`, `pci_ids`, `amdxdna_ids`, `amdxdna_drm_open()/close()`, ioctl table, `amdxdna_probe()/remove()`, and `amdxdna_drm_drv`.
- Dependencies/integration: wires per-device `amdxdna_dev_info` from `npu*_regs.c`, initializes IOMMU mode, sysfs, PM, GEM, context, and device-specific ops (`aie2_ops` here).
- Risks/study notes: open binds SVA unless forced-IOVA mode is enabled; remove destroys notifier workqueue before unplug/cleanup, so any late HMM work interactions are worth checking; ioctl locking largely centralizes on `xdna->dev_lock`.

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_pci_drv.h`
- Purpose: shared driver-private declarations for AMD XDNA PCI devices, client state, logging, device info tables, and device ops vtable.
- Key symbols/config: logging macros, `XDNA_MBZ_DBG`, `amdxdna_dev_ops`, `amdxdna_dev_info`, `amdxdna_dev`, `amdxdna_client`, and helpers `amdxdna_iova_on()/amdxdna_pasid_on()`.
- Dependencies/integration: included by nearly every AMD XDNA source file.
- Risks/study notes: `amdxdna_dev` embeds IOMMU group/domain state globally, so address-mode assumptions are device-wide while PASID validity is per-client.

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_pm.c`
- Purpose: generic runtime/system PM bridge for AMD XDNA devices.
- Key symbols/config: autosuspend delay `5000 ms`, `amdxdna_pm_suspend()/resume()`, `amdxdna_pm_resume_get()`, `amdxdna_pm_suspend_put()`, `amdxdna_pm_init()/fini()`.
- Dependencies/integration: delegates actual device suspend/resume to `dev_info->ops`; higher-level query/set/submit paths call `resume_get` wrappers around operations needing hardware access.
- Risks/study notes: `amdxdna_pm_resume_get()` forcibly sets suspended state on resume failure; PM init immediately arms autosuspend after marking device active, so missing reference counting elsewhere can cause unexpected suspend timing.

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_pm.h`
- Purpose: PM API header plus helper for dropping `dev_lock` around runtime resume.
- Key symbols/config: `amdxdna_pm_resume_get_locked()` unlocks `dev_lock`, resumes, then relocks.
- Dependencies/integration: used by query/set/DPM code to avoid lock inversion with PM core.
- Risks/study notes: callers must tolerate state changes while `dev_lock` is temporarily dropped.

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_sysfs.c`
- Purpose: exports small sysfs surface for device type, VBNV string, and firmware version.
- Key symbols/config: attributes `device_type`, `vbnv`, `fw_version`; `amdxdna_sysfs_init()/fini()`.
- Dependencies/integration: probe calls init after hardware bring-up; remove/probe-failure call fini.
- Risks/study notes: values are read directly from `dev_info` and cached firmware version fields, so visibility depends on successful firmware query during init.

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_ubuf.c`
- Purpose: wraps pinned user pages as exportable dma-bufs for BO creation from userspace VA lists or dma-buf FDs.
- Key symbols/config: `amdxdna_ubuf_priv`, dma-buf ops (`map`, `unmap`, `mmap`, `vmap`, `release`), and `amdxdna_get_ubuf()`.
- Dependencies/integration: used by GEM BO creation when `args->vaddr` encodes a VA table; relies on `pin_user_pages_fast()` and memlock accounting.
- Risks/study notes: long-term writable GUP pins are expensive and policy-sensitive; error path sets generic `-ENOMEM` for partial pin failures; mmap faults insert PFNs directly from pinned pages.

## `sources/bpf-next/drivers/accel/amdxdna/amdxdna_ubuf.h`
- Purpose: declaration for user-buffer dma-buf creation helper.
- Key symbols/config: `amdxdna_get_ubuf()`.
- Dependencies/integration: consumed by GEM BO creation path only in this subset.
- Risks/study notes: header is intentionally thin; behavior is entirely in `amdxdna_ubuf.c`.

## `sources/bpf-next/drivers/accel/amdxdna/npu1_regs.c`
- Purpose: NPU1 static register map, firmware path, runtime config defaults, DPM table, firmware feature table, and exported `dev_npu1_info`.
- Key symbols/config: `npu1_default_rt_cfg`, `npu1_dpm_clk_table`, `npu1_fw_feature_table`, `npu1_dev_priv`, BAR index/base constants.
- Dependencies/integration: selected by `(device=0x1502, rev=0x0)` in `amdxdna_pci_drv.c`; uses `npu1_set_dpm` and `aie2_ops`.
- Risks/study notes: feature support is firmware-minor-version dependent; `hwctx_limit` is only 6 here, materially different from later NPUs.

## `sources/bpf-next/drivers/accel/amdxdna/npu4_regs.c`
- Purpose: NPU4 static register/feature definition and exported `dev_npu4_info`.
- Key symbols/config: `npu4_default_rt_cfg` adds preemption-related runtime config IDs; `npu4_dpm_clk_table`; `npu4_fw_feature_table` enables command, preempt, temporal-only, app-health, then all features for major 7.
- Dependencies/integration: selected by `(0x17f0, rev 0x10)` and uses `npu4_set_dpm`.
- Risks/study notes: multiple clock-gating config types are applied for one category; feature-table entries overlap by major/minor and accumulate feature bits in `aie2_check_protocol()`.

## `sources/bpf-next/drivers/accel/amdxdna/npu5_regs.c`
- Purpose: NPU5 register map/device info, largely reusing NPU4 tables and callbacks with a different firmware path and BAR naming.
- Key symbols/config: `npu5_dev_priv`, `dev_npu5_info`.
- Dependencies/integration: selected by `(0x17f0, rev 0x11)`; inherits `npu4_default_rt_cfg`, `npu4_dpm_clk_table`, `npu4_fw_feature_table`, and `npu4_set_dpm`.
- Risks/study notes: reuse reduces duplication but means any NPU5-specific deviation must be handled elsewhere; firmware path differs from NPU4.

## `sources/bpf-next/drivers/accel/amdxdna/npu6_regs.c`
- Purpose: NPU6 register map/device info, again reusing NPU4-era config/DPM/feature tables.
- Key symbols/config: `npu6_dev_priv`, `dev_npu6_info`.
- Dependencies/integration: selected by `(0x17f0, rev 0x20)`; still points firmware path at `"amdnpu/17f0_10/"`.
- Risks/study notes: firmware path reuse stands out and should be confirmed against packaging expectations; otherwise structurally mirrors NPU5.

## `sources/bpf-next/drivers/accel/drm_accel.c`
- Purpose: DRM core support for accelerator minors: class/device registration, debugfs, and `accel_open()` plumbing.
- Key symbols/config: `accel_minors_xa`, `accel_class`, `accel_debugfs_register()`, `accel_set_device_instance_params()`, `accel_open()`, `accel_core_init()/exit()`.
- Dependencies/integration: generic infrastructure used by accelerator drivers like AMD XDNA and Ethos-U through `DEFINE_DRM_ACCEL_FOPS`/`accel_open`.
- Risks/study notes: stub open swaps file operations dynamically via `replace_fops`; any driver relying on shared `f_mapping` or open-count semantics inherits this behavior.

## `sources/bpf-next/drivers/accel/ethosu/Kconfig`
- Purpose: build-time enablement for the Arm Ethos-U DRM accelerator driver.
- Key symbols/config: `CONFIG_DRM_ACCEL_ARM_ETHOSU`, dependencies on `DRM_ACCEL`, ARM/ARM64 or `COMPILE_TEST`, and selects `DRM_GEM_DMA_HELPER`, `DRM_SCHED`, `GENERIC_ALLOCATOR`.
- Dependencies/integration: turns on the `ethosu.o` aggregation in the matching Makefile.
- Risks/study notes: no PCI/IOMMU assumptions here; this is a platform-device NPU driver.

## `sources/bpf-next/drivers/accel/ethosu/Makefile`
- Purpose: build composition for the Ethos-U driver.
- Key symbols/config: `ethosu-y += ethosu_drv.o ethosu_gem.o ethosu_job.o`.
- Dependencies/integration: tied to `CONFIG_DRM_ACCEL_ARM_ETHOSU`.
- Risks/study notes: only three source objects, so most behavior is concentrated in those files plus shared DRM helpers.

## `sources/bpf-next/drivers/accel/ethosu/ethosu_device.h`
- Purpose: Ethos-U hardware register definitions, command opcode enum, and main `ethosu_device` structure.
- Key symbols/config: NPU register offsets, ID/config/status bitfields, large `enum ethosu_cmds`, `ETHOSU_SRAM_REGION`, `ethosu_device`, and `ethosu_is_u65()`.
- Dependencies/integration: shared by Ethos-U driver, GEM validation, and job submission code.
- Risks/study notes: command enum mixes U65/U85-only values; region semantics matter because validated cmdstreams compute per-region size and output-write sets from these opcodes.

## `sources/bpf-next/drivers/accel/ethosu/ethosu_drv.c`
- Purpose: top-level platform DRM driver for Ethos-U NPUs, with ioctls, probe/remove, reset/resume/suspend, SRAM pool setup, and NPU info exposure.
- Key symbols/config: query/BO ioctls, `ethosu_open()/postclose()`, `ethosu_drm_driver`, `ethosu_reset()`, `ethosu_device_resume()/suspend()`, `ethosu_sram_init()`, `ethosu_probe()/remove()`.
- Dependencies/integration: uses GEM DMA helpers, DRM accel fops, runtime PM, clock bulk APIs, genalloc SRAM pool, and job scheduler setup from `ethosu_job.c`.
- Risks/study notes: reset programs memory region routing and AXI attributes directly; cmdstream BOs are forced `NO_MMAP`; runtime PM autosuspend is only 50 ms, much more aggressive than AMD XDNA.

## `sources/bpf-next/drivers/accel/ethosu/ethosu_drv.h`
- Purpose: small private per-file structure for Ethos-U.
- Key symbols/config: `ethosu_file_priv` with `edev` and `drm_sched_entity`.
- Dependencies/integration: populated in `ethosu_open()` and used by job submission.
- Risks/study notes: no extra locking/state beyond scheduler entity, so per-file behavior is intentionally thin.

## `sources/bpf-next/drivers/accel/ethosu/ethosu_gem.c`
- Purpose: Ethos-U GEM DMA object management plus command-stream BO creation and software validation/parsing of NPU command buffers.
- Key symbols/config: GEM funcs, `ethosu_gem_create_with_handle()`, `ethosu_validated_cmdstream_info`, command-state parser helpers (`cmd_state_init`, `cmd_to_addr`, `dma_length`, `feat_matrix_length`, `calc_sizes*`), and `ethosu_gem_cmdstream_copy_and_validate()`.
- Dependencies/integration: validated cmdstream metadata is later consumed by job submission to verify region BO sizes and set implicit dependency direction.
- Risks/study notes: validator is security-critical because it derives max region accesses from untrusted command words; several cases are explicitly TODO or architecture-switched (`NPU_OP_RESIZE` warns only); correctness of U65/U85 opcode alias handling deserves close review.

## `sources/bpf-next/drivers/accel/ethosu/ethosu_gem.h`
- Purpose: Ethos-U GEM object declarations and validated-cmdstream metadata.
- Key symbols/config: `ethosu_validated_cmdstream_info`, `ethosu_gem_object`, `to_ethosu_bo()`, and BO creation prototypes.
- Dependencies/integration: used by GEM and job code.
- Risks/study notes: `info != NULL` is used as a marker that a BO is a cmdstream BO, not a data BO.

## `sources/bpf-next/drivers/accel/ethosu/ethosu_job.c`
- Purpose: Ethos-U scheduler, IRQ completion, timeout/reset handling, and submit ioctl implementation.
- Key symbols/config: `ethosu_job_hw_submit()`, fence ops, reservation/dependency helpers, `ethosu_job_push()`, scheduler backend ops, IRQ handlers, `ethosu_job_timedout()`, and `ethosu_ioctl_submit*()`.
- Dependencies/integration: consumes validated cmdstream metadata from GEM, uses DRM scheduler for serialization, runtime PM for power residency, and device registers to program region bases and queue base.
- Risks/study notes: timeout recovery force-suspends/resumes the device and restarts the scheduler; submit path rejects region-2 BOs when SRAM is requested; dependency direction comes from `output_region[]`, so validator mistakes become synchronization bugs.

## `sources/bpf-next/drivers/accel/ethosu/ethosu_job.h`
- Purpose: Ethos-U job structure and job-layer API.
- Key symbols/config: `ethosu_job` with cmd BO, region BO list, SRAM size, scheduler fences, and `kref`.
- Dependencies/integration: used by driver open/close and submit path.
- Risks/study notes: fixed `region_bo` arrays are sized by `NPU_BASEP_REGION_MAX`, matching hardware region registers.

## `sources/bpf-next/drivers/accel/habanalabs/Kconfig`
- Purpose: build-time enablement for HabanaLabs accelerator driver and optional NVMe direct-I/O feature.
- Key symbols/config: `CONFIG_DRM_ACCEL_HABANALABS`, optional `CONFIG_HL_HLDIO`, strong x86/PCI dependencies, and multiple subsystem selects.
- Dependencies/integration: controls the top-level Habana Makefile and optional `common/hldio.o`.
- Risks/study notes: `HL_HLDIO` documents operational constraints directly in Kconfig, especially PCI P2P DMA and IOMMU passthrough assumptions.

## `sources/bpf-next/drivers/accel/habanalabs/Makefile`
- Purpose: build aggregation for the HabanaLabs driver across common and ASIC-specific subtrees.
- Key symbols/config: includes `common/Makefile`, `gaudi2/Makefile`, `gaudi/Makefile`, `goya/Makefile`, and conditionally adds `common/debugfs.o`.
- Dependencies/integration: final module is `habanalabs.o`.
- Risks/study notes: object set is highly fragmented; common code is only one layer of the build graph.

## `sources/bpf-next/drivers/accel/habanalabs/common/Makefile`
- Purpose: lists common HabanaLabs source files and includes MMU/PCI sub-makefiles.
- Key symbols/config: `HL_COMMON_FILES` includes driver/device/context/memory/CS/security/state-dump code; `common/hldio.o` is conditional on `CONFIG_HL_HLDIO`.
- Dependencies/integration: feeds the parent Makefile’s `habanalabs-y`.
- Risks/study notes: CB, MMU, and submission code are all in “common”, so hardware specializations likely layer atop these interfaces.

## `sources/bpf-next/drivers/accel/habanalabs/common/asid.c`
- Purpose: ASID bitmap allocator for Habana device contexts.
- Key symbols/config: `hl_asid_init()/fini()`, `hl_asid_alloc()`, `hl_asid_free()`, and reservation of ASID 0 for kernel/device CPU.
- Dependencies/integration: relies on `hdev->asic_prop.max_asid` and per-device `asid_mutex`.
- Risks/study notes: `hl_asid_free()` validates against `HL_KERNEL_ASID_ID` and max range but does not lock, so caller-side serialization assumptions matter.

## `sources/bpf-next/drivers/accel/habanalabs/common/command_buffer.c`
- Purpose: Habana command-buffer allocation, optional MMU mapping, mmap integration, pooling, handle lifecycle, and related ioctl support.
- Key symbols/config: `cb_map_mem()/cb_unmap_mem()`, `hl_cb_alloc()`, mmap-buffer behavior hooks, `hl_cb_create()/destroy()/info()`, kernel CB helpers, and pool/VA-pool init/fini.
- Dependencies/integration: uses device MMU APIs, coherent DMA allocation, gen_pool-based VA and pool allocators, mmap memory manager callbacks, and per-context ASID state.
- Risks/study notes: latency-sensitive submit path explicitly uses `GFP_ATOMIC` for kernel-context CBs; MMU mapping is unsupported for kernel context; handle destruction is decoupled from actual CB lifetime, so “destroyed while still in use” is an expected state rather than a hard error.
