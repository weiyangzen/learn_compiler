## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_smi_events.c`
Purpose: implements the KFD SMI event file descriptor path, with per-client event filtering, FIFO buffering, poll/read/write file ops, and helpers that format/report runtime GPU/SVM/process events to userspace.

Important symbols/configuration:
- `struct kfd_smi_client` stores the event mask, per-open `kfifo`, wait queue, originating `pid`, `suser` privilege bit, and `dev`.
- `KFD_MAX_KFIFO_SIZE` is the fixed client buffer cap; `kfd_smi_ev_write` updates the enabled event bitmask via `uint64_t`.
- `kfd_smi_ev_fops` exposes `poll`, `read`, `write`, `release` on an anon-inode FD created by `kfd_smi_event_open`.
- `kfd_smi_event_add` formats text messages into `KFD_SMI_EVENT_MSG_SIZE` buffers, then `add_event_to_kfifo` multicasts to subscribed clients.
- Event producers include reset, thermal throttling, VM fault, page fault, migration, queue eviction/restore, unmap, and process start/end helpers.

Dependencies:
- Linux core facilities: anon inodes, wait queues, polling, `kfifo`, spinlocks, RCU, `copy_{to,from}_user`.
- AMDGPU/KFD hooks: `amdgpu_reset_get_desc`, `amdgpu_dpm_get_thermal_throttling_counter`, VM task info lookup, KFD process lookup/refcounting.
- Event formatting and mask macros come from KFD UAPI/private headers.

Integration role:
- Bridges internal KFD/AMDGPU state changes to a textual userspace event stream.
- Several SVM paths in `kfd_svm.c` call these helpers for page fault, migration, queue restore, and GPU unmap observability.

Risks:
- `kfd_smi_ev_read` dequeues under lock before `copy_to_user`; a failed copy drops the event permanently.
- FIFO overflow only logs `pr_debug` and silently drops events.
- `kfd_smi_event_add` does not visibly clamp `len` before `kfifo_in`; correctness depends on message macros staying within `KFD_SMI_EVENT_MSG_SIZE`.
- `list_empty(&dev->smi_clients)` is checked without lock/RCU in `kfd_smi_event_add`; likely benign fast-path, but worth reviewing against list mutation rules.

Study notes:
- Follow `pid`/`suser` filtering in `kfd_smi_ev_enabled` to understand per-process vs privileged subscriptions.
- Queue restore reschedule events are emitted from delayed restore logic in SVM, so this file is also part of recovery telemetry.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_smi_events.h`
Purpose: public internal header for KFD SMI event entry points.

Important symbols/configuration:
- Declares `kfd_smi_event_open` plus all event producer helpers used by reset, VM fault, SVM migration/page-fault, queue, unmap, and process lifecycle code.
- Forward-declares `struct amdgpu_reset_context`.

Dependencies:
- Relies on KFD/AMDGPU types such as `struct kfd_node`, `struct kfd_process_device`, `ktime_t`, and `struct mm_struct`.

Integration role:
- Defines the narrow API boundary between event producers elsewhere in KFD and the event transport implementation in `kfd_smi_events.c`.

Risks:
- No inline docs here; callers must know semantic details such as whether `pid==0` means broadcast filtering is bypassed.

Study notes:
- Use this as the index of which subsystems emit SMI notifications; it closely mirrors the event surface exposed to userspace.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_svm.c`
Purpose: core KFD shared virtual memory implementation: range tracking, notifier integration, DMA mapping, GPU page-table updates, migration triggers, retry-fault recovery, queue eviction/restore, deferred range mutation, and CRIU checkpoint/restore metadata handling.

Important symbols/configuration:
- Global policy knobs: `AMDGPU_SVM_RANGE_RESTORE_DELAY_MS`, `AMDGPU_SVM_RANGE_RETRY_FAULT_PENDING`, and `max_svm_range_pages`.
- Range lifecycle helpers: `svm_range_new/free`, `svm_range_add`, `svm_range_split*`, `svm_range_clone`, `svm_range_unlink`, notifier add/remove/update.
- VRAM backing management: `struct svm_range_bo` refcounting, `svm_range_vram_node_new/free`, async release, eviction worker/fence handling.
- Mapping path: `svm_range_dma_map*`, `svm_range_map_to_gpu(s)`, `svm_range_unmap_from_gpu(s)`, `svm_range_get_pte_flags`, `svm_range_validate_and_map`.
- MMU-notifier/recovery path: `svm_range_cpu_invalidate_pagetables`, `svm_range_evict`, delayed `svm_range_restore_work`, deferred list worker.
- Retry fault path: `svm_range_restore_pages`, `svm_range_best_restore_location`, `svm_fault_allowed`, automatic unregistered-range creation.
- Userspace ioctl/CRIU path: `svm_range_set_attr`, `svm_range_get_attr`, `svm_ioctl`, `kfd_criu_*`.

Dependencies:
- Heavy coupling to Linux MM/HMM/MMU interval notifier APIs, DRM exec/TTM, dma-fence, DMA mapping, workqueues, interval trees, and page migration.
- AMDGPU-specific VM/PT update and fence APIs, XGMI topology/coherency checks, reset domains, IRQ timestamp handling, memory reservation accounting.
- KFD process/device bookkeeping, migration helpers, queue quiesce/resume, and SMI event emission.

Integration role:
- This is the central SVM coordinator between CPU VMAs, GPU page tables, device-local VRAM, process queue control, and userspace SVM ioctls.
- It emits SMI events for observability and depends on topology/XGMI information for placement and coherency decisions.

Risks:
- Concurrency is intricate: `svms->lock`, `prange->lock`, `prange->migrate_mutex`, mmap lock, notifier sequencing, spinlocks, and deferred work all interact.
- Several code paths intentionally allow partial success without rollback (`svm_range_set_attr` after transactional list updates), so failures can leave changed mappings/placement.
- Deferred child-range splitting plus notifier updates is fragile; `svm_range_skip_recover` and `child_list` handling deserve close review for stale faults/UAF prevention.
- Mapping correctness depends on architecture/version-specific `svm_range_get_pte_flags`; any new IP revision needs explicit treatment.
- VRAM eviction and BO reuse logic waits on list state/fences and uses spin loops (`list_empty_careful`), which are subtle under teardown or heavy contention.
- Some TODOs remain visible: deferred validation/map ops in `svm_range_handle_list_op`, and access-loss GPU unmaps in `svm_range_set_attr`.

Study notes:
- Read in layers: range model and locks first, then map/unmap/validate path, then notifier eviction/restore, then retry-fault recovery, then ioctl/CRIU code.
- The comments above `svm_range_validate_and_map`, `svm_range_add`, and notifier handlers are the key design notes.
- Watch how XNACK mode flips behavior: queue eviction/restore vs retry-fault-driven remap, memory reservation, and accessibility bitmap use.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_svm.h`
Purpose: internal SVM data model and API surface, with full implementation exposed only under `CONFIG_HSA_AMD_SVM`.

Important symbols/configuration:
- `SVM_RANGE_VRAM_DOMAIN` tags VRAM-backed DMA addresses; `SVM_ADEV_PGMAP_OWNER` chooses HMM owner identity.
- `struct svm_range_bo` models shared VRAM BO backing plus eviction fence/work/refcount.
- `enum svm_work_list_ops` and `struct svm_work_list_item` define deferred range mutations.
- `struct svm_range` is the core tracked object: interval-tree membership, DMA mappings per GPU, BO backing, attributes, notifier, deferred/child lists, accessibility bitmaps, mapping state, queue refcount.
- Inline `svm_range_lock/unlock` pair with `memalloc_noreclaim_save/restore`, so range locking also suppresses reclaim recursion.
- Declares SVM init/fini, ioctl, retry-fault restore, deferred work, CRIU, VRAM, DMA unmap, XNACK switching, and utility lookups.
- Fallback `#else` stubs return neutral errors or no-ops when SVM is disabled.

Dependencies:
- Pulls in Linux locking/MM headers plus `amdgpu.h` and `kfd_priv.h`.
- Public macro `KFD_IS_SVM_API_SUPPORTED` depends on `adev->kfd.pgmap.type` or `apu_prefer_gtt`.

Integration role:
- Shared contract between KFD SVM implementation and the rest of amdkfd/topology/AMDGPU code.
- Also gates feature exposure: callers can compile against stubs when SVM support is off.

Risks:
- `svm_range_lock` doing memory-allocation mode switching is easy to miss during maintenance.
- The header comment documents many invariants, but some field names in comments are misspelled/outdated (`perferred`, `perfetch`), suggesting drift risk.

Study notes:
- The `struct svm_range` comment is the best compact map of the subsystem state machine.
- Compare the real declarations here against the fallback stubs to understand what higher layers expect when SVM is absent.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_topology.c`
Purpose: builds and maintains the KFD topology model and sysfs view for CPU/GPU nodes, memory/cache/io-link/p2p-link/perf properties, GPU add/remove events, and capability reporting.

Important symbols/configuration:
- Global state: `topology_device_list`, `sys_props`, `topology_lock`, `topology_crat_proximity_domain`.
- Device lookup helpers by proximity domain, GPU ID, or enumeration index.
- Sysfs show/build/remove code for system properties, nodes, memory banks, caches, io-links, p2p-links, and perf groups.
- Initialization path: `kfd_topology_init` creates/parses a CPU VCRAT, updates sysfs, and patches additional non-CRAT info.
- GPU hot-add path: `kfd_topology_add_device[_locked]`, `kfd_generate_gpu_id`, `kfd_assign_gpu`, cache/iolink/p2p filling, capability population.
- GPU remove/update path: `kfd_topology_remove_device`, `kfd_topology_update_io_links`, `kfd_update_svm_support_properties`.
- Helpers for link flags (`no atomics`, `non coherent`), recommended SDMA engines, indirect/p2p link creation, NUMA/APIC conversion, debugfs iteration.

Dependencies:
- Linux sysfs/kobject APIs, DMI, PCI/PCIe capability queries, cpufreq, CRC16, rwsems, lists.
- CRAT/VCRAT generation/parsing helpers, device cgroup permission checks, queue/debug helpers, AMDGPU cache/memory/XGMI/RAS data.
- Includes `kfd_svm.h` to expose SVM capability in topology properties.

Integration role:
- Presents the public HSA topology view for KFD userspace and mirrors runtime GPU availability/removal.
- Encodes key feature visibility such as render node minor, engine counts, cache shapes, coherency, atomics, and SVM support.

Risks:
- Sysfs construction is allocation-heavy and stateful; partial failures can leave complex teardown paths.
- Global mutable topology with proximity-domain renumbering on removal means consumers must treat IDs as dynamic.
- `kfd_update_svm_support_properties` only rebuilds sysfs on enable path in the visible code; disable path clears the bit in memory but does not visibly refresh sysfs.
- Multiple capability bits are patched after CRAT parsing; correctness depends on these fixups staying aligned with evolving hardware rules.

Study notes:
- Read in three passes: global list/sysfs plumbing, GPU add/remove mechanics, then per-feature property patching.
- The code distinguishes direct `io_links` from indirect/peer `p2p_links`; that matters for topology interpretation and SDMA recommendations.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_topology.h`
Purpose: declares the topology data structures shared across amdkfd and the optional SVM capability update API.

Important symbols/configuration:
- `struct kfd_node_properties` is the main exported node descriptor: counts, clocks, IDs, capability bits, debug properties, engine/queue sizing, and public name.
- `struct kfd_mem_properties`, `kfd_cache_properties`, `kfd_iolink_properties`, `kfd_perf_properties` mirror sysfs-exposed sub-objects.
- `struct kfd_topology_device` packages one topology node plus lists of all sub-properties and sysfs/kobject handles.
- `struct kfd_system_properties` stores global topology metadata and root kobjects.
- `CACHE_SIBLINGMAP_SIZE` and watchpoint mask constants shape cache/debug encoding.
- `kfd_update_svm_support_properties` is conditionally declared/stubbed under `CONFIG_HSA_AMD`.

Dependencies:
- Linux DMI/types/list/sysfs headers plus `kfd_crat.h`.
- Uses `struct kfd_node`, `struct amdgpu_device`, and kobject/sysfs types.

Integration role:
- Defines the ABI-facing in-kernel representation from which `kfd_topology.c` builds sysfs.
- Provides the structural contract for CRAT parsing and topology population code.

Risks:
- Many fields are user-visible through sysfs, so layout/semantics drift can create compatibility issues even without a formal C ABI.
- Fixed-size arrays like `name[32]` and `sibling_map[128]` rely on producers staying within bounds.

Study notes:
- This header is the compact schema for the topology subsystem; pair it with the `*_show` functions in `kfd_topology.c` to see which fields are exposed.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/soc15_int.h`
Purpose: defines SOC15/SOC21 interrupt source IDs and extraction macros for interrupt-handler entries.

Important symbols/configuration:
- Source IDs such as `SOC15_INTSRC_VMC_FAULT`, `SOC15_INTSRC_SDMA_TRAP`, `SOC21_INTSRC_SDMA_ECC`.
- Field extractors: `SOC15_CLIENT_ID_FROM_IH_ENTRY`, `SOC15_SOURCE_ID_FROM_IH_ENTRY`, `SOC15_VMID_FROM_IH_ENTRY`, `SOC15_PASID_FROM_IH_ENTRY`, `SOC15_NODEID_FROM_IH_ENTRY`, and four context ID getters.

Dependencies:
- Depends on `soc15_ih_clientid.h` and `le32_to_cpu`.
- Assumes a specific interrupt ring entry layout indexed as `entry[0]`, `entry[3]`, `entry[4..7]`.

Integration role:
- Low-level binary-tooling header for decoding GPU interrupt payloads into VMID/PASID/node/context fields used by KFD fault and trap handlers.

Risks:
- These are raw bitfield macros with no type checking; any ring format change would silently misdecode data.
- The source IDs are hardware-generation-specific and easy to misuse outside their intended ASIC families.

Study notes:
- Treat this as format documentation for IH entries; useful when tracing VM fault routing into SVM recovery code.

## `sources/bpf-next/drivers/gpu/drm/amd/amdxcp/Makefile`
Purpose: build glue for the `amdxcp` submodule.

Important symbols/configuration:
- `amdxcp-y := amdgpu_xcp_drv.o`
- `obj-$(CONFIG_DRM_AMDGPU) += amdxcp.o`

Dependencies:
- Entire submodule is built only when `CONFIG_DRM_AMDGPU` is enabled.

Integration role:
- Packages the XCP platform-device DRM helper as a separate AMDGPU-linked object.

Risks:
- Minimal file; main maintenance risk is forgetting to add new sources here if the module grows.

Study notes:
- Confirms the subdirectory currently contributes a single implementation unit.

## `sources/bpf-next/drivers/gpu/drm/amd/amdxcp/amdgpu_xcp_drv.c`
Purpose: manages a pool of lightweight platform-backed DRM devices for AMD XCP, with allocation, free, and global teardown helpers exported to other kernel code.

Important symbols/configuration:
- `MAX_XCP_PLATFORM_DEVICE` caps the pool at 64.
- `struct xcp_device` embeds `struct drm_device` and its owning `platform_device`.
- `amdgpu_xcp_driver` is a minimal DRM driver descriptor with `DRIVER_GEM | DRIVER_RENDER`.
- Global state: `pdev_num`, `xcp_dev[]`, `xcp_mutex`.
- Exported APIs: `amdgpu_xcp_drm_dev_alloc`, `amdgpu_xcp_drm_dev_free`, `amdgpu_xcp_drv_release`.

Dependencies:
- Linux module/platform-device/devres infrastructure and DRM core allocation helpers.
- Uses `guard(mutex)` locking style and `devm_drm_dev_alloc`.

Integration role:
- Provides an alloc/free abstraction for creating synthetic DRM render devices associated with AMD XCP partitions or similar subdevices.

Risks:
- `pdev_num` is `int8_t`; safe under the current max 64, but easy to overlook if the cap changes.
- The allocation path does not call DRM registration here; consumers must understand that this only allocates/devres-wraps the device.
- State is indexed by first free slot; external lifetime must match `amdgpu_xcp_drm_dev_free` or `amdgpu_xcp_drv_release` to avoid leaking platform devices.

Study notes:
- Follow the devres group open/release pattern: it is the main ownership mechanism around the platform device and DRM object.
- `module_exit` only tears down remaining allocated devices; there is no module init path in this file.

## `sources/bpf-next/drivers/gpu/drm/amd/amdxcp/amdgpu_xcp_drv.h`
Purpose: declares the small exported API for the XCP DRM-device helper.

Important symbols/configuration:
- `amdgpu_xcp_drm_dev_alloc`
- `amdgpu_xcp_drm_dev_free`
- `amdgpu_xcp_drv_release`

Dependencies:
- Requires `struct drm_device` from included consumers.

Integration role:
- Lets other AMDGPU code allocate/free XCP-specific DRM devices without exposing internal pool state.

Risks:
- Header is intentionally thin; callers need to know allocation semantics from the `.c` file.

Study notes:
- Use together with the Makefile and implementation to understand the entire submodule surface; there is no additional abstraction here.

## `sources/bpf-next/drivers/gpu/drm/amd/display/Kconfig`
Purpose: Kconfig menu for AMD display engine features under AMDGPU.

Important symbols/configuration:
- `DRM_AMD_DC` enables the “new display engine”; defaults `y` with architecture/compiler guards and selects `CEC_*`, `SND_HDA_COMPONENT`, and conditionally `DRM_AMD_DC_FP`.
- `DRM_AMD_DC_FP` gates floating-point support needed by DCN-based SoCs.
- `DRM_AMD_DC_SI` enables DC for Southern Islands when both `DRM_AMDGPU_SI` and `DRM_AMD_DC` are set.
- `DEBUG_KERNEL_DC` and `DRM_AMD_SECURE_DISPLAY` add debug KGDB and secure-display features.

Dependencies:
- Heavily conditioned on `DRM`, `DRM_AMDGPU`, arch support, Clang restrictions, `DEBUG_FS`, `KGDB`, and kernel FPU support.

Integration role:
- Controls whether the display subtree and FPU-dependent pieces, including `amdgpu_dm`, are compiled and which optional features become reachable.

Risks:
- The compiler/architecture guard on `DRM_AMD_DC` is a functional build constraint, not just preference; enabling it incorrectly can trigger stack blowups per the help text.
- `DRM_AMD_SECURE_DISPLAY` is debugfs-dependent, so feature availability is tied to a debug-oriented config.

Study notes:
- This file is the authoritative build-time feature matrix for the AMD display subsystem in this subset.

## `sources/bpf-next/drivers/gpu/drm/amd/display/Makefile`
Purpose: top-level Makefile for the AMD display subtree, setting include paths, feature flags, and recursively including sub-Makefiles for DAL/DC-related libraries.

Important symbols/configuration:
- Extensive `subdir-ccflags-y` include path setup for `dc/*`, `modules/*`, and `dmub/inc`.
- `-DBUILD_FEATURE_TIMING_SYNC=0` explicitly disables that feature at compile time.
- `DAL_LIBS` lists included component directories: `amdgpu_dm`, `dc`, `modules/freesync`, `modules/color`, `modules/info_packet`, `modules/power`, `dmub/src`, `modules/hdcp`.
- `AMD_DAL` constructs the list of subordinate Makefiles and `include $(AMD_DAL)` pulls them in.

Dependencies:
- Depends on `RELATIVE_AMD_DISPLAY_PATH` / `FULL_AMD_DISPLAY_PATH` variables being defined by parent build logic.

Integration role:
- Central build orchestrator for the AMD display stack, wiring submodule object lists and shared include visibility.

Risks:
- This build structure is path-sensitive; missing or mis-set `FULL_AMD_DISPLAY_PATH` breaks the subtree.
- The compile-time feature define is easy to miss because it is injected globally rather than through Kconfig.

Study notes:
- This file is the entry point for understanding how display sources are assembled; the sub-Makefiles only contribute object lists.

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/Makefile`
Purpose: object list and conditional build rules for the `amdgpu_dm` display-manager portion of DAL.

Important symbols/configuration:
- Built only when `CONFIG_DRM_AMD_DC` is non-empty.
- Base objects include `amdgpu_dm.o`, plane/crtc/irq/helpers/services/color/PSR/replay/quirks/wb/colorop/ISM and others.
- `dc_fpu.o` is added only under `CONFIG_DRM_AMD_DC_FP`.
- `amdgpu_dm_hdcp.o` is always included in this visible list; debugfs objects are conditional on `CONFIG_DEBUG_FS`.
- Adds `-I$(FULL_AMD_DISPLAY_PATH)/dc` and appends full paths into `AMD_DISPLAY_FILES`.

Dependencies:
- Tied directly to Kconfig toggles from `display/Kconfig`.
- Relies on `AMDDALPATH`, `FULL_AMD_DISPLAY_PATH`, and `AMD_DISPLAY_FILES` from upper Makefiles.

Integration role:
- Defines the concrete compilation unit set for the AMDGPU display manager layer within the larger display build.

Risks:
- Feature-specific source inclusion is split across Kconfig and Makefile, so auditing compiled behavior requires checking both.
- `ifneq ($(CONFIG_DRM_AMD_DC),)` means this subtree disappears entirely when DC is off.

Study notes:
- Use this as the source inventory for `amdgpu_dm`; it is the fastest way to see which implementation files participate under different configs.
