## `sources/bpf-next/include/uapi/drm/i915_drm.h`
- Purpose: massive Intel i915 userspace ABI header covering legacy DRI paths, GEM buffer management, execbuffer submission, context/VM management, perf/OA, engine discovery, memory-region queries, and newer extension-based object/context creation.
- Important symbols/configuration: `struct i915_user_extension` is the core forward-compat pattern; engine taxonomy is `enum drm_i915_gem_engine_class` plus `struct i915_engine_class_instance`; execution centers on `drm_i915_gem_execbuffer2`, `drm_i915_gem_exec_object2`, and many `I915_EXEC_*` / `EXEC_OBJECT_*` flags; capability discovery is split between `GETPARAM` (`I915_PARAM_*`) and `QUERY` (`DRM_I915_QUERY_*`).
- Important symbols/configuration: modern allocation/configuration paths are `drm_i915_gem_create_ext` with extensions for memory regions, protected content, and PAT; context setup uses `drm_i915_gem_context_create_ext`, `drm_i915_gem_context_param`, engine maps, load-balance/bond/parallel-submit extensions; VM separation uses `drm_i915_gem_vm_control`.
- Dependencies: includes `drm.h` and relies heavily on DRM integer types, ioctl builder macros, syncobj/sync_file conventions, clip rect types, and GEM handle semantics. Many structs embed user pointers as `__u64` for compat.
- Integration role: this is the contract user drivers and tooling use to discover hardware topology, create BOs, choose placement/caching, submit work to specific engines or engine maps, synchronize via fences/syncobjs, inspect perf streams, and manage protected/PXP or local-memory behaviors.
- Risks: ABI is extremely compatibility-sensitive; many fields are MBZ/reserved and must stay zero; old and new interfaces coexist (`GEM_EXECBUFFER` removed, legacy tiling/caching/set-domain semantics still documented); many flags have coupled rules (`FENCE_OUT` requires WR ioctl, extension chains require zeroed reserved fields, some caching/set-domain APIs are rejected on newer discrete platforms).
- Study notes: read in layers: `GETPARAM`/`QUERY` discovery first, then BO creation/mmap, then submission (`exec_object2`/`execbuffer2`), then context engine maps/extensions, then perf/query/memory-region extensions. The file also documents migration away from ad hoc ioctls toward extension chains and query blobs.

## `sources/bpf-next/include/uapi/drm/ivpu_accel.h`
- Purpose: Intel VPU/NPU DRM uAPI for device parameter queries, GEM-like BO allocation, command submission, explicit command queues, buffer waiting, and metric streaming/profiling.
- Important symbols/configuration: ioctl IDs cover `GET_PARAM`, `BO_CREATE`, `BO_INFO`, `SUBMIT`, `BO_WAIT`, metric streamer start/stop/data/info, explicit `CMDQ_*`, and `BO_CREATE_FROM_USERPTR`; `drm_ivpu_param` exposes device/context/firmware/capability metadata via `DRM_IVPU_PARAM_*`.
- Important symbols/configuration: BO policy is encoded in `DRM_IVPU_BO_*` flags for high memory, mappability, DMA range, read-only, and cache mode; submissions use `drm_ivpu_submit` or `drm_ivpu_cmdq_submit` with buffer handle arrays and per-job priority; `drm_ivpu_cmdq_create` adds queue-level priority and `DRM_IVPU_CMDQ_FLAG_TURBO`.
- Dependencies: includes `drm.h`; all cross-ABI pointers are `__u64`; uses GEM handles and ioctl numbering in the DRM command range.
- Integration role: userspace opens the device to get an implicit context, queries hardware/firmware limits, allocates BOs or wraps user memory, submits command buffers to compute queues, waits via BO activity, and optionally collects profiling samples from metric streamer instances.
- Risks: several items are explicitly deprecated (`CONTEXT_PRIORITY`, copy engine); most flags fields are reserved/MBZ and must stay zero; userptr creation requires page alignment and is capability-gated; metric streamer uses bounded buffers and delayed reads can lose samples.
- Study notes: the design is simpler than i915 or panthor: one param struct, one BO lifecycle, one standard submit path plus an opt-in explicit command queue path. Capability probing via `DRM_IVPU_PARAM_CAPABILITIES` is central because several advanced ioctls are optional.

## `sources/bpf-next/include/uapi/drm/lima_drm.h`
- Purpose: compact Lima DRM ABI for Mali-400/450 class GPUs, exposing parameter queries, GEM allocation/info, GP/PP task submission, waits, and lightweight context creation.
- Important symbols/configuration: GPU identification uses `enum drm_lima_param_gpu_id` and `enum drm_lima_param`; BO creation is `drm_lima_gem_create` with `LIMA_BO_FLAG_HEAP`; task inputs are `drm_lima_gp_frame`, `drm_lima_m400_pp_frame`, and `drm_lima_m450_pp_frame`.
- Important symbols/configuration: submission uses `drm_lima_gem_submit` with BO usage flags `LIMA_SUBMIT_BO_READ/WRITE`, pipe selection `LIMA_PIPE_GP/PP`, and optional explicit sync via `LIMA_SUBMIT_FLAG_EXPLICIT_FENCE` and syncobj handles.
- Dependencies: includes `drm.h`; relies on GEM handle semantics and DRM ioctl macros; frame payloads are register images rather than abstract descriptors.
- Integration role: userspace builds hardware-facing GP/PP frame state, allocates backing BOs, submits tasks against a context, and blocks on BO completion when CPU access is needed.
- Risks: frame structs look hardware-near and likely require exact generation-specific register layouts; PP frame type differs between Mali-400 and Mali-450; explicit sync semantics are narrow and depend on correct syncobj usage; timeouts are absolute nanoseconds.
- Study notes: this file is intentionally minimal. The most important distinction is that command submission passes prebuilt frame/register blocks, not a generalized command-stream or VM abstraction.

## `sources/bpf-next/include/uapi/drm/msm_drm.h`
- Purpose: Qualcomm MSM/Adreno DRM ABI spanning param query/set, GEM lifecycle, CPU prep/fini, command submission, fences/syncobjs, submitqueues, madvise, and newer VM_BIND-based virtual memory management.
- Important symbols/configuration: `drm_msm_param` exposes `MSM_PARAM_*` capabilities, including the opt-in `MSM_PARAM_EN_VM_BIND`; BO policy is `MSM_BO_*`; GEM metadata is multiplexed through `drm_msm_gem_info` with `MSM_INFO_*`; CPU synchronization uses `drm_msm_gem_cpu_prep/fini`.
- Important symbols/configuration: submission is centered on `drm_msm_gem_submit`, with per-buffer `drm_msm_gem_submit_bo`, reloc-based `drm_msm_gem_submit_cmd`/`reloc`, fence-fd and syncobj flags, plus queue selection; newer address-space management is `drm_msm_vm_bind` with `drm_msm_vm_bind_op`.
- Dependencies: includes `drm.h`; depends on fixed-width types, `DRM_IO*` macros, and syncobj concepts. The file explicitly documents ABI constraints: use `__u64` instead of pointers, keep natural alignment, and only extend ioctls compatibly at the tail.
- Integration role: older userspace can use per-submit BO tables and reloc patching; newer userspace can enable VM_BIND once, allocate IOVA explicitly, maintain resident sets outside submit ioctls, and synchronize VM updates with fences/syncobjs and dedicated submitqueues.
- Risks: `MSM_PARAM_EN_VM_BIND` is a one-way mode switch with broad semantic changes; some params are deprecated or write-only debugging hooks (`COMM`, `CMDLINE`, `SYSPROF`); submit flags are dense and cross-coupled; reloc entries must be sorted; many modes change fault recovery behavior.
- Study notes: this header captures a transition from classic reloc-driven GEM submit to explicit VM management. Read it as two models sharing one file: legacy submit/reloc flow and modern VM_BIND/submitqueue flow.

## `sources/bpf-next/include/uapi/drm/nouveau_drm.h`
- Purpose: Nouveau DRM ABI mixing older channel/pushbuf/GEM interfaces with newer VM init/bind and async exec/sync primitives for NVIDIA hardware.
- Important symbols/configuration: device metadata comes from `drm_nouveau_getparam` and `NOUVEAU_GETPARAM_*`; classic execution uses `drm_nouveau_channel_alloc`, GEM domains/tiling flags, `drm_nouveau_gem_pushbuf`, BO tables, relocs, and push segments; CPU sync uses `drm_nouveau_gem_cpu_prep/fini`.
- Important symbols/configuration: newer synchronization and VM plumbing use `drm_nouveau_sync`, `drm_nouveau_vm_init`, `drm_nouveau_vm_bind_op`, `drm_nouveau_vm_bind`, and `drm_nouveau_exec`; there is also SVM support (`drm_nouveau_svm_init/bind`) and zcull query info.
- Dependencies: includes `drm.h`; all user pointers are `__u64`; ioctl namespace is split, with legacy IDs at low numbers and GEM at `0x40+`.
- Integration role: userspace can still use legacy pushbuf submission built around channel objects and reloc patching, or adopt the newer VM_BIND/EXEC path with explicit VA mappings and sync objects. The header preserves both because Nouveau serves multiple generations and userspace stacks.
- Risks: many interfaces are marked deprecated (`SETPARAM`, notifier/gpuobj alloc, some grobj-era concepts); several subsystems coexist with overlapping purpose; SVM header fields are bit-packed and validation-sensitive; async VM_BIND semantics require explicit wait/signal sync arrays.
- Study notes: the key architectural split is “classic pushbuf” versus “explicit VM + exec.” For research, track which structs belong to which model before following flags or ioctl numbers.

## `sources/bpf-next/include/uapi/drm/nova_drm.h`
- Purpose: minimal, explicitly unstable DRM test uAPI for the in-development Nova driver, used to exercise infrastructure rather than promise a stable contract.
- Important symbols/configuration: only three operations exist: `GETPARAM`, `GEM_CREATE`, and `GEM_INFO`; the sole documented param is `NOVA_GETPARAM_VRAM_BAR_SIZE`; BO structs only expose handle and size.
- Dependencies: includes `drm.h`; ioctl numbers are expressed through an `enum` instead of `#define`, explicitly to support Rust bindgen resolution.
- Integration role: provides a tiny surface for querying VRAM BAR size and creating/querying GEM objects while the driver and surrounding infrastructure are under development.
- Risks: the file says “Do not use, this is not a stable uAPI”; no extension or reserved-field scheme beyond simple pads is present; semantics can change without stable-ABI guarantees.
- Study notes: treat this as scaffolding. The notable design detail is the Rust-bindgen-friendly enum-based ioctl constants, which differs from the conventional macro style in neighboring DRM headers.

## `sources/bpf-next/include/uapi/drm/omap_drm.h`
- Purpose: OMAP DRM ABI for chipset query/setparam, GEM allocation, deprecated CPU prep/fini, and GEM mmap-info retrieval, including tiled buffer support for the TILER unit.
- Important symbols/configuration: `drm_omap_param` uses `OMAP_PARAM_CHIPSET_ID`; BO creation uses `drm_omap_gem_new` with scanout, cache mode (`CACHED/WC/UNCACHED`), and tile mode (`TILED_8/16/32`) flags; tiled allocation sizes are described through `union omap_gem_size`.
- Dependencies: includes `drm.h`; uses standard DRM ioctl numbering and GEM handle conventions.
- Integration role: userspace allocates linear or tiled buffers consumable by DSS/display hardware, optionally manages coarse CPU cache prep/fini, and asks `drm_omap_gem_info` for the mmap offset plus virtual size needed for mapping.
- Risks: CPU prep/fini ioctls are explicitly deprecated; tiled buffers have a distinction between virtual mmap size and physical backing size; flag combinations encode format/container assumptions that userspace must honor.
- Study notes: this is an older, focused GEM/display-oriented ABI. The most nontrivial detail is the TILER-aware size/flag model and the note that tiled mmap size differs from physical object size.

## `sources/bpf-next/include/uapi/drm/panfrost_drm.h`
- Purpose: Panfrost DRM ABI for Mali job-manager GPUs, covering BO creation/mapping, parameter queries, render-job submission, optional JM contexts, BO sync/madvise/labels, and debug-oriented perf counters.
- Important symbols/configuration: core ioctls are `SUBMIT`, `WAIT_BO`, `CREATE_BO`, `MMAP_BO`, `GET_PARAM`, `GET_BO_OFFSET`, `MADVISE`, `SET_LABEL_BO`, `JM_CTX_CREATE/DESTROY`, `SYNC_BO`, `QUERY_BO_INFO`; unstable perf counter ioctls are separately called out.
- Important symbols/configuration: submission uses `drm_panfrost_submit` with job descriptor address `jc`, sync objects, BO handle lists, requirements like `PANFROST_JD_REQ_FS`/`CYCLE_COUNT`, and optional `jm_ctx_handle`; BO creation flags are `PANFROST_BO_NOEXEC`, `HEAP`, and `WB_MMAP`.
- Dependencies: includes `drm.h`; uses GEM handles, syncobj handles, DRM ioctl macros, and explicit `__u64` userspace pointers.
- Integration role: userspace allocates BOs, obtains GPU offsets and mmap offsets, builds job descriptors in GPU memory, submits them with dependency syncobjs, and optionally isolates workloads in custom JM contexts with priority control.
- Risks: perfcnt ioctls are intentionally unstable and gated by a module parameter; `PANFROST_BO_WB_MMAP` conflicts with `PANFROST_BO_HEAP`; imported BOs need special handling surfaced via `QUERY_BO_INFO`; many fields require zero padding.
- Study notes: this is a job-manager-era interface, not the newer CSF model. The header also includes coredump decoding structs, which are ABI-visible helpers for userspace tooling rather than submission primitives.

## `sources/bpf-next/include/uapi/drm/panthor_drm.h`
- Purpose: Panthor DRM ABI for newer Mali CSF hardware, with strong extensibility rules, device queries, VM creation/binding, BO lifecycle, scheduling groups/queues, tiler heaps, BO sync/labels, and userspace MMIO mapping for flush IDs.
- Important symbols/configuration: the file starts with ABI design rules and introduces `drm_panthor_obj_array` plus `DRM_PANTHOR_OBJ_ARRAY()` for versioned indirect arrays; synchronization is unified through `drm_panthor_sync_op`; device discovery is `drm_panthor_dev_query` with typed payloads for GPU, CSIF, timestamp, and group-priority info.
- Important symbols/configuration: VM flow is `VM_CREATE`, `VM_BIND`, `VM_GET_STATE`, with per-op flags for read-only/noexec/uncached map and optional async queueing; execution flow is group-centric: create queues, create a group bound to a VM and core masks, submit per-queue command streams through `drm_panthor_group_submit`.
- Important symbols/configuration: BOs support `NO_MMAP` and `WB_MMAP`, optional `exclusive_vm_id`, explicit mmap-offset querying, explicit BO sync for cache maintenance, and imported-BO detection via `BO_QUERY_INFO`; tiler heaps are first-class objects with chunk sizing and in-flight throttling.
- Dependencies: includes `drm.h`; uses enum-based ioctl generation macro `DRM_IOCTL_PANTHOR()`, object-array versioning, syncobj/timeline-syncobj conventions, and fixed-width pointers everywhere.
- Integration role: this is a modern explicit GPU API: userspace queries hardware limits, creates a VM, binds BOs into that VM, creates scheduling groups and queues with explicit priorities/core masks, submits GPU command streams, and tracks failures via VM/group state ioctls.
- Risks: padding and MBZ enforcement is pervasive; async VM_BIND can render a VM permanently unusable (`DRM_PANTHOR_VM_STATE_UNUSABLE`); queue/group/core-mask parameters are constrained by queried hardware masks and allowed priorities; imported BOs are explicitly non-coherent and require `BO_SYNC`.
- Study notes: the file is unusually self-describing. Read it top-down: ABI rules, object-array/versioning, device queries, VM model, BO model, scheduling groups, then tiler heaps and MMIO details. Compared with `panfrost_drm.h`, this is the CSF-era explicit scheduling/VM interface rather than a simple job-manager submission ABI.
