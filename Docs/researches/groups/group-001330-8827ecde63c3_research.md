## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ttm.c`
- Purpose: AMDGPU’s TTM backend implementation. It owns BO placement/eviction policy, GPU-assisted moves/fills, GART binding, userptr page handling, VRAM/GTT/on-chip memory manager init, reserved VRAM regions, and debugfs memory access paths.
- Important symbols: `amdgpu_evict_flags()` decides eviction destinations; `amdgpu_bo_move()` is the main move path; `amdgpu_move_blit()` and `amdgpu_ttm_copy_mem_to_mem()` use SDMA/buffer funcs plus temporary GART windows; `amdgpu_ttm_map_buffer()` synthesizes CPU-inaccessible access via GART mappings; `amdgpu_ttm_tt_{create,populate,unpopulate}` implement TTM TT lifecycle; `amdgpu_ttm_backend_{bind,unbind}` manage GART bindings; `amdgpu_ttm_tt_pde_flags()` / `...pte_flags()` define VM mapping attributes.
- Memory/configuration model: extends TTM with AMD-specific placements (`AMDGPU_PL_GDS/GWS/OA/PREEMPT/DOORBELL/MMIO_REMAP`), buffer-func enable/disable state, per-entity GART windows, VRAM reservation regions, and an MMIO-remap singleton BO. `amdgpu_bo_driver` wires these hooks into TTM.
- Dependencies: Linux DMA/SG/IOMMU/MM subsystems, DRM TTM core, AMDGPU BO/VM/GART/rings/schedulers, HMM for userptr, PSP/ATOM helpers for VRAM reservation sizing, and debugfs.
- Integration role: central bridge between generic TTM and AMDGPU hardware memory paths. Other driver code relies on it for BO migration, buffer clearing, page-table flags, imported dma-buf binding, firmware-reserved VRAM marking, reset-time GART rebinding, and debug tooling.
- Risks: many state-dependent fast/slow paths make correctness hinge on placement type, visibility, contiguity, and `buffer_funcs_enabled`; userptr/imported SG handling must pair map/unmap exactly; MMIO-remap/export code depends on callers validating I/O placement and peer DMA policy; fallback `ttm_bo_move_memcpy()` only works for CPU-visible/contiguous cases, so failed accel moves can still be terminal.
- Study notes: follow lifecycles in this order: TTM hook table -> BO move path -> GART bind/unbind -> TT populate/unpopulate -> device init/fini. The newer MMIO-remap path (`amdgpu_ttm_mmio_remap_alloc_sgt`, singleton MMIO_REMAP BO) is a notable non-page-backed export case.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ttm.h`
- Purpose: shared declarations for the AMDGPU TTM layer.
- Important symbols: placement IDs `AMDGPU_PL_*`; `struct amdgpu_gtt_mgr`; `struct amdgpu_ttm_buffer_entity` for scheduler entity + GART windows; `struct amdgpu_mman` as the driver-wide memory-management state; `struct amdgpu_copy_mem`; copy flag packing macros `AMDGPU_COPY_FLAGS_SET/GET`.
- Configuration surface: defines the AMD-specific placement namespace on top of `TTM_PL_PRIV`, maximum GART window transfer size (`AMDGPU_GTT_MAX_TRANSFER_SIZE`), reserved VRAM region IDs, and per-device memory manager fields such as TTM pools, move/clear entities, SDMA debug BO, and reservation bookkeeping.
- Dependencies: TTM placement/resource manager APIs, DRM scheduler, HMM, GMC, and VRAM manager interfaces.
- Integration role: internal contract between `amdgpu_ttm.c` and the rest of AMDGPU. Callers use it to initialize/finalize memory management, allocate GART space, clear/fill/copy BOs, query CPU visibility, operate userptr TTs, and export MMIO-remap SG tables.
- Risks: copy-flag bitfield layout is effectively a cross-module ABI with SDMA/copy emitters; `amdgpu_mman` is highly stateful and must be initialized/finalized in the same order as `amdgpu_ttm.c`; helper prototypes such as userptr and MMIO-remap SG APIs are easy to misuse without the locking/placement assumptions enforced in the `.c`.
- Study notes: treat this header as the map of AMDGPU memory domains and TTM extension points; the inline helpers `amdgpu_compute_gart_address()` and `amdgpu_gtt_node_to_byte_offset()` explain how the window-based copy path computes addresses.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ucode.c`
- Purpose: firmware/microcode utility layer. It validates blobs, prints firmware headers for debug, chooses firmware load paths, names ucode IDs, publishes sysfs version attributes, requests/releases firmware files, and copies firmware payloads into the driver BO used for PSP/SMU/direct loading.
- Important symbols: `amdgpu_ucode_validate()` only checks `fw->size` against header `size_bytes`; `amdgpu_ucode_get_load_type()` maps ASIC/load-mode policy; `amdgpu_ucode_init_single_fw()` is the key payload slicer for many header formats and `AMDGPU_UCODE_ID`s; `amdgpu_ucode_init_bo()` packs all enabled firmware pieces into `adev->firmware.fw_buf`; `amdgpu_ucode_request()` is the common firmware loader/validator.
- Dependencies: Linux firmware API, sysfs, many firmware header structs from `amdgpu_ucode.h`, and large amounts of `adev` IP-state populated elsewhere (`gfx.rlc.*`, `mes`, `psp`, `pm`, `sdma`, etc.).
- Integration role: common firmware plumbing used by per-IP init code. It abstracts over direct load vs PSP packaging, legacy filename mapping, and header-version differences so IP blocks can register firmware info in a uniform way.
- Risks: payload extraction is highly header-version/ID specific; any mismatch between blob format and switch logic can silently copy the wrong subimage. Validation is shallow: it verifies total size, not offsets/ranges of subcomponents. `amdgpu_ucode_request()` intentionally returns `-ENODEV` on request failure, which affects probe/error handling upstream.
- Study notes: the most important paths are `amdgpu_ucode_get_load_type()`, `amdgpu_ucode_request()`, and `amdgpu_ucode_init_single_fw()`. The many `*_print_*_hdr()` helpers are debug-oriented but also document the expected header layouts.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ucode.h`
- Purpose: firmware metadata/schema header for AMDGPU microcode blobs plus public firmware-loading declarations.
- Important symbols: `struct common_firmware_header` base format; versioned header structs for MC/SMC/PSP/TA/GFX/RLC/SDMA/MES/DMCU/DMCUB/IMU/VPE/UMSCH_MM/GPU_INFO; `union amdgpu_firmware_header`; `enum AMDGPU_UCODE_ID`; `struct amdgpu_firmware_info`; `struct amdgpu_firmware`.
- ABI/binary-tooling relevance: this file is the on-disk firmware schema used by the driver to parse raw binaries. Offsets, sizes, and version fields here directly govern how `amdgpu_ucode.c` slices and uploads payloads.
- Dependencies: `amdgpu_socbb.h` for GPU info bounding-box payloads, plus generic firmware/device types referenced through prototypes.
- Integration role: shared contract across all firmware-consuming IP blocks and the common ucode loader. `adev->firmware.ucode[]` is indexed by `enum AMDGPU_UCODE_ID`, so this enum is effectively the firmware inventory for the driver.
- Risks: structure versioning is dense and additive; parsers must match exact major/minor combinations. There are multiple legacy packaging formats, variable-length arrays, and subimage offsets, so bounds checking matters. Typos like `UNKOWN` in enums are harmless internally but show the header is not a polished external ABI.
- Study notes: read this together with `amdgpu_ucode_init_single_fw()` to see which fields are operationally important. `UCODE_MAX_PSP_PACKAGING` hints at header-space assumptions for PSP packaging density.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_umc.c`
- Purpose: UMC RAS/error-handling implementation for ECC poison, page retirement, address translation, and per-channel iteration.
- Important symbols: `amdgpu_umc_page_retirement_mca()` translates an MCA error address into retired-page records and persists bad pages; `amdgpu_umc_handle_bad_pages()` is the main bad-page ingestion path using direct query, firmware query, or SMU EEPROM records; `amdgpu_umc_pasid_poison_handler()` selects reset/retirement flow by platform generation and virtualization state; `amdgpu_umc_loop_channels()` abstracts iteration across node/UMC/channel topology.
- Dependencies: AMDGPU RAS manager, EEPROM control, SMU/DPM ECC queries, PSP address translation, KFD poison/ECC hooks, and UMC-IP-version-specific helpers such as `umc_v6_7_convert_error_address()`.
- Integration role: connects hardware ECC/poison reporting to the generic AMDGPU RAS framework, bad-page persistence, GPU reset policy, and KFD notification. It is the UMC-side policy layer above per-generation register/address-decoding code.
- Risks: behavior is heavily gated by platform mode (`xgmi.connected_to_cpu`, APU, SR-IOV, uniras, firmware vs direct query). Error-address storage is bounded by `max_ras_err_cnt_per_query`, so truncation handling matters. The function currently allocates `err_data->err_addr` before `page_retirement_lock` and may allocate it again in some query branches without freeing the first buffer first, which is worth auditing.
- Study notes: separate the concerns: address translation (`*_convert_error_address`, `amdgpu_umc_mca_to_addr`, `amdgpu_umc_pa2mca`), page retirement, and interrupt/reset dispatch. The topology helpers and `active_mask` logic are key for multi-node/AID parts.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_umc.h`
- Purpose: UMC RAS interface and topology helpers.
- Important symbols: address conversion macros (`ADDR_OF_*`, `OFFSET_IN_256B_BLOCK`), iteration macros (`LOOP_UMC_*`), EEPROM encoding flags (`UMC_CHANNEL_IDX_V2`, `UMC_NPS_SHIFT`), `struct amdgpu_umc_ras` callback table, `struct amdgpu_umc` runtime state, and public helpers for poison handling and address conversion.
- Configuration/model: `struct amdgpu_umc` captures topology (`channel_inst_num`, `umc_inst_num`, `node_inst_num`, `active_mask`), retirement granularity, channel index tables, and generation-specific callback hooks. `struct amdgpu_umc_ras` is the main per-IP specialization surface.
- Dependencies: `amdgpu_ras.h`, `amdgpu_mca.h`, and TA/PSP address-query types used by function pointers.
- Integration role: internal contract between generic UMC RAS logic and per-generation UMC implementations. The callback table lets newer hardware plug in error-count querying, MCA parsing, PA/MCA translation, and flip-bit derivation without changing generic code.
- Risks: macro-based iteration assumes an `adev` variable in scope; EEPROM field reuse (`retired_page` carrying channel/NPS metadata) is compact but fragile and format-sensitive.
- Study notes: understand this header before reading generation-specific `umc_v*` code; it defines what generic UMC expects hardware-specific backends to supply.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_umr.h`
- Purpose: ioctl/data definitions for AMDGPU debugfs register and wave/GPR inspection interfaces.
- Important symbols: `struct amdgpu_debugfs_regs2_iocdata`, `_v2`, and `struct amdgpu_debugfs_gprwave_iocdata`; per-open state structs `amdgpu_debugfs_regs2_data` / `...gprwave_data`; ioctl command enums and `_IOWR` definitions.
- ABI relevance: these structs and ioctl numbers are the binary interface for user space tooling talking to the debugfs MMIO inspection endpoints. `v2` extends register-state selection with `xcc_id`.
- Dependencies: Linux ioctl encoding and an external `struct amdgpu_device` declaration from the including translation unit.
- Integration role: pure interface header consumed by debugfs implementation elsewhere; it packages GRBM/SRBM selectors, queue/wave selectors, and per-file state.
- Risks: debugfs ioctls are not stable UAPI in the same way as DRM ioctls, but they are still binary interfaces for tooling. Structure layout changes must preserve command compatibility if old tooling is expected to keep working.
- Study notes: this file contains no logic; its value is in documenting the selector knobs exposed by the debug register/wave readers.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_umsch_mm.c`
- Purpose: multimedia UMSCH IP block implementation for VCN/VPE scheduling firmware: ring setup, firmware loading, PSP command-buffer execution, BO allocation for firmware/data/logs, and IP-block lifecycle hooks.
- Important symbols: `amdgpu_umsch_mm_submit_pkt()` and `amdgpu_umsch_mm_query_fence()` are the basic submission/wait helpers; `amdgpu_umsch_mm_init_microcode()` loads and registers `umsch_mm_4_0_0.bin`; `amdgpu_umsch_mm_allocate_ucode_buffer()` / `...data_buffer()` copy firmware sections into VRAM BOs; `umsch_mm_v4_0_ring_funcs` defines the ring ops; `umsch_mm_v4_0_ip_block` registers the IP block callbacks.
- Dependencies: common AMDGPU ring infrastructure, firmware loader (`amdgpu_ucode_request`), PSP firmware execution, doorbell/writeback allocation, BO creation APIs, debugfs, and version-specific functions from `umsch_mm_v4_0.h`.
- Integration role: packages UMSCH-MM as a standard AMDGPU IP block with `early_init/sw_init/hw_init/...` entry points. It also bridges common firmware packaging with UMSCH-specific BO layout and ring programming.
- Risks: IP-version support is narrow (`VCN 4.0.5/4.0.6` only in this file); firmware/data BOs are freed in `hw_fini`, so resume paths must recreate them reliably via `load_microcode`; PSP-vs-direct register writes are split through command-buffer behavior in the header macro layer.
- Study notes: read with `amdgpu_umsch_mm.h` and the version-specific `umsch_mm_v4_0.*` code. The debugfs firmware-log reader shows the firmware’s ring-buffer format and host/firmware coordination fields.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_umsch_mm.h`
- Purpose: shared definitions for the multimedia UMSCH scheduler block.
- Important symbols: engine and priority enums (`UMSCH_SWIP_ENGINE_TYPE`, `UMSCH_CONTEXT_PRIORITY_LEVEL`); command/input structs for resource setup and queue add/remove; `struct amdgpu_umsch_fwlog`; `struct umsch_mm_funcs`; `struct amdgpu_umsch_mm`.
- Configuration/model: `struct amdgpu_umsch_mm` stores ring registers, firmware handles, BO-backed ucode/data/cmd/log buffers, start addresses parsed from firmware, VMID/engine masks, AGDB doorbell indices, and a hidden mutex used by inline lock helpers.
- Dependencies: common AMDGPU ring/BO/device types and version-specific backends providing the function table.
- Integration role: internal ABI between generic UMSCH-MM lifecycle code and per-version implementations. The macros `umsch_mm_*` dispatch through `funcs`, and `WREG32_SOC15_UMSCH` abstracts direct register writes vs PSP command-buffer recording.
- Risks: the register-write macro mutates `adev->umsch_mm.cmd_buf_curr_ptr` when PSP loading is active, so callers must ensure command buffer bounds/lifetime externally. Queue/resource input structs are firmware-facing and therefore sensitive to layout changes.
- Study notes: this header is the control-plane schema for firmware commands. `struct amdgpu_umsch_mm` plus `WREG32_SOC15_UMSCH` explain how the same code path supports both direct programming and PSP-mediated programming.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_userq.c`
- Purpose: user-mode queue manager for create/free, mapping/unmapping/preemption/restore, hang detection, per-queue fence handling, VM validation for restore, suspend/resume/reset integration, and doorbell registration.
- Important symbols: `amdgpu_userq_create()`/`amdgpu_userq_ioctl()` implement the main API; `amdgpu_userq_detect_and_reset_queues()` escalates from per-queue reset to full GPU reset; `amdgpu_userq_start_hang_detect_work()` schedules timeout-based queue health checks; `amdgpu_userq_vm_validate()` revalidates BOs, userptr pages, PDEs, and eviction fences before restore; helper state transitions are centralized in `amdgpu_userq_{map,unmap,preempt,restore}_helper()`.
- Dependencies: DRM auth/runtime PM/exec, AMDGPU reset and VM subsystems, HMM/userptr support, doorbells, userq fence driver, eviction fence manager, and per-IP `adev->userq_funcs[]` implementations.
- Integration role: per-file/process queue manager layered on top of existing VM, BO, fence, and reset machinery. It keeps queue objects tied to a process VM, tracks doorbell-to-queue lookup in `adev->userq_doorbell_xa`, and coordinates with eviction/resume/reset flows.
- Risks: correctness depends on queue state transitions plus many cross-subsystem locks (`userq_mutex`, VM root BO reservation, reset-domain sem, xarray locks). Queue restoration is only safe after full VM/userptr revalidation; improper VA unmaps are treated as fatal enough to wait on eviction fences. Per-queue hangs can trigger full GPU reset if targeted reset fails or is unsupported.
- Study notes: follow one queue lifecycle end-to-end: validate user VAs -> pin doorbell BO -> create MQD/fence driver -> map -> fence/hang detection -> eviction/preempt -> restore -> destroy. The most complex logic is restore after eviction, especially `amdgpu_userq_vm_validate()` and its userptr/HMM retry path.
