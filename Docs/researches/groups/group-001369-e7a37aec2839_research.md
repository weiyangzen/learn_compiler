## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_chardev.c`
Purpose: implements `/dev/kfd` lifecycle, `mmap`, and the bulk of the KFD userspace ABI via ioctl handlers. It is the main bridge from `uapi/linux/kfd_ioctl.h` into process, queue, memory, event, SVM, CRIU, and debugging subsystems.

Important symbols/configuration:
- `kfd_fops`, `kfd_chardev_init`, `kfd_chardev_exit`, `kfd_open`, `kfd_release`, `kfd_mmap`.
- `AMDKFD_IOCTL_DEF`, `AMDKFD_IOCTL_DEF_V`, and `amdkfd_ioctls[]` define the ioctl dispatch table and per-command flags/validation.
- `kfd_ioctl` centralizes ABI size handling, compat checks, capability checks for checkpoint/restore, user copy, and optional validator invocation.
- Queue path: `set_queue_properties_from_user`, `kfd_ioctl_create_queue`, `destroy/update/set_cu_mask/get_queue_wave_state`.
- Memory path: `alloc/free/map/unmap_memory_*`, `get_available_memory`, `acquire_vm`, dma-buf import/export.
- Process-wide features: events, SVM/XNACK, CRIU checkpoint/restore, runtime enable, debug trap control, secondary process creation.

Dependencies:
- KFD core/process state from `kfd_priv.h`.
- Queue/device managers: `kfd_device_queue_manager.h`, PQM/DQM helpers.
- AMDGPU interop: `amdgpu_amdkfd.h`, `amdgpu_dma_buf.h`.
- SVM and debug/event plumbing: `kfd_svm.h`, `kfd_smi_events.h`, `kfd_debug.h`.
- Linux VFS, mm, dma-buf, ptrace, compat, capability, and usercopy APIs.

Integration role:
- Owns process attachment to the char device: `open` creates a `kfd_process`, `release` tears it down.
- Converts opaque user ABI into internal `kfd_process_device`, `queue_properties`, `kgd_mem`, and CRIU/debug state transitions.
- Encodes KFD-specific mmap offsets (`DOORBELL`, `EVENTS`, `RESERVED_MEM`, `MMIO`) for later `mmap` decoding.
- Enforces important policy gates: 32-bit userspace rejection, same-process FD usage, `CAP_CHECKPOINT_RESTORE`/`CAP_SYS_ADMIN`, non-primary-process restrictions for USERPTR/SVM/debug.

Risks:
- Heavy lock and lifetime coupling around `p->mutex`, `event_mutex`, SVM locks, fd refs, and process refs; changes here can easily deadlock or leak objects.
- Many ioctls support partial progress (`n_success` in map/unmap, staged CRIU restore); callers must handle restart semantics correctly.
- Validation is uneven: some handlers have strong `access_ok`/size checks, others rely on lower layers after copying pointers/handles.
- CRIU logic intentionally delays BO private-data handling and fd installation to avoid leaks; reordering this flow is risky.
- `kfd_ioctl` trusts the static table for ABI sizes and command rewriting; any mismatch with UAPI struct definitions is ABI-sensitive.

Study notes:
- Read it as layers: char-dev setup, generic ioctl dispatcher, then feature clusters.
- The dispatch table is the quickest map of supported ABI surface.
- `kfd_mmap` and `args->mmap_offset` conventions are tightly coupled to allocation ioctls and userspace expectations.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_crat.c`
Purpose: parses ACPI CRAT tables into KFD topology objects and synthesizes virtual CRATs for CPUs/GPUs when firmware tables are absent or insufficient.

Important symbols/configuration:
- Static cache-description tables (`kaveri_cache_info`, `vega10_cache_info`, `sienna_cichlid_cache_info`, etc.) plus fallback `dummy_cache_info`.
- `kfd_parse_crat_table` and subtype parsers: `kfd_parse_subtype_cu/mem/cache/iolink`.
- `kfd_get_gpu_cache_info` selects cache metadata by `asic_type` or `KFD_GC_VERSION`, sometimes deriving it from `adev->gfx.config`.
- Virtual CRAT generation: `kfd_create_crat_image_virtual`, `kfd_create_vcrat_image_cpu`, `kfd_create_vcrat_image_gpu`.
- GPU topology helpers: `kfd_fill_gpu_direct_io_link_to_cpu`, `kfd_fill_gpu_xgmi_link_to_gpu`, `kfd_fill_gpu_memory_affinity`, `kfd_find_numa_node_in_srat`.

Dependencies:
- ACPI/SRAT/DSDT access, NUMA/cpumask APIs, PCI topology.
- KFD topology objects from `kfd_topology.h`/`kfd_priv.h`.
- AMDGPU hardware descriptors, XGMI bandwidth/hops, gfx config, CU info.

Integration role:
- Converts firmware or synthesized platform data into `kfd_topology_device` lists used elsewhere for node properties, memory heaps, caches, IO links, and debug capability reporting.
- Bridges raw ASIC/gfx configuration into HSA-style cache/memory/link descriptors.
- Supports multi-GPU/XGMI topologies by adding reverse/bidirectional links and large-BAR-aware CPU<->GPU links.

Risks:
- Cache metadata is partly hardcoded per ASIC generation; missing updates fall back to `dummy_cache_info`, which is explicitly temporary.
- `kfd_parse_subtype_cache` assumes compute-unit info has already populated ID bases before cache parsing.
- Virtual GPU CRAT uses fixed `VCRAT_SIZE_FOR_GPU`; overflow is guarded, but new subtype growth could break assumptions.
- Proximity-domain and NUMA association logic mixes ACPI, PCI, and synthetic numbering; incorrect mapping would distort topology exposed to userspace.

Study notes:
- Separate two responsibilities: parsing external CRAT vs building virtual CRAT.
- The most ABI-sensitive structures come from `kfd_crat.h`; this C file mainly fills/parses them.
- `kfd_get_gpu_cache_info` is the key maintenance hotspot when new IP versions land.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_crat.h`
Purpose: defines the packed CRAT/VCRAT wire format, subtype constants/flags, and the small public API for creating/parsing CRAT images and retrieving GPU cache info.

Important symbols/configuration:
- Packed ABI structs: `crat_header`, `crat_subtype_computeunit`, `memory`, `cache`, `tlb`, `ccompute`, `iolink`, `crat_subtype_generic`.
- Constants for subtype IDs, flag bitfields, interface types, reserved lengths, and fixed `CRAT_SIBLINGMAP_SIZE`.
- `COMPUTE_UNIT_CPU` / `COMPUTE_UNIT_GPU` flags drive virtual image creation.
- `struct kfd_gpu_cache_info` is the compact internal description consumed by topology-building code.

Dependencies:
- Only `linux/types.h` plus forward declaration of `struct kfd_node`; designed as a low-level format header.

Integration role:
- Acts as the ABI/layout contract between firmware-like CRAT blobs, KFD parsers/builders, and topology consumers.
- `#pragma pack(1)` and fixed-size arrays make layout stability explicit.

Risks:
- Layout is ABI-critical; comments explicitly warn not to change `CRAT_SIBLINGMAP_SIZE`.
- Packed structs can hide alignment pitfalls if directly dereferenced on architectures sensitive to unaligned access.
- Several reserved fields/length macros mean future extension must preserve existing binary layout.

Study notes:
- This file is best read alongside `kfd_crat.c`; the header gives the schema, the C file gives the population/parsing rules.
- The distinction between CRAT flags and KFD/HSA-derived capability flags matters when tracing topology translation.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_debug.c`
Purpose: implements KFD debug-trap event delivery, runtime/debugger coordination, per-device watchpoints, and device/queue/process exception querying for the newer debug ABI.

Important symbols/configuration:
- Event path: `kfd_dbg_ev_raise`, `kfd_dbg_ev_query_debug_event`, `debug_event_write_work_handler`, `kfd_set_dbg_ev_from_interrupt`.
- Runtime bridge: `kfd_dbg_send_exception_to_runtime`, plus runtime-related states embedded in `kfd_process->runtime_info`.
- Trap session control: `kfd_dbg_trap_enable`, `activate`, `deactivate`, `disable`.
- Execution control: `kfd_dbg_trap_set_wave_launch_override`, `set_wave_launch_mode`, `set_flags`.
- Watchpoints: `kfd_dbg_trap_set_dev_address_watch`, `clear_dev_address_watch`, device watch-id allocation helpers.
- Snapshot/query helpers: `kfd_dbg_trap_query_exception_info`, `kfd_dbg_trap_device_snapshot`.

Dependencies:
- KFD process/queue/device structures from `kfd_priv.h`.
- Queue manager/debug runlist helpers from `kfd_device_queue_manager.h`.
- Topology lookups for device capabilities.
- AMDGPU debug hooks via `kfd2kgd` and MES integration.

Integration role:
- Consumes interrupts/exceptions from hardware-facing code, stores exception state on queues/devices/processes, and signals debuggers through a file descriptor write.
- Coordinates debugger state with runtime mode, queue suspension/resume, GFX-off control, VMID reservation, and MES shader-debugger programming.
- Serves as the implementation behind `AMDKFD_IOC_DBG_TRAP` operations dispatched in `kfd_chardev.c`.

Risks:
- Concurrency is delicate: `event_mutex`, `p->mutex`, workqueues, and semaphore handshakes are all involved in debug/runtime transitions.
- Watchpoint ownership is per-device and globally capacity-limited (`MAX_WATCH_ADDRESSES == 4`); failure/unwind paths must release IDs correctly.
- Exception data for VM faults is heap-backed and optionally cleared on query; lifetime mistakes would leak or stale-read.
- Activation/deactivation toggles hardware state (`enable_debug_trap`, `disable_debug_trap`, GFX off, runlist refresh); partial failure handling is critical.

Study notes:
- The code cleanly separates notification state from hardware programming; follow `kfd_dbg_trap_enable -> activate -> event raise/query`.
- Many branches depend on ASIC features (`per_vmid`, MES, CWSR workaround, GWS support) exposed by helpers in `kfd_debug.h`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_debug.h`
Purpose: declares the debug-event/debug-trap interface used by the rest of KFD and encodes several ASIC/firmware feature predicates inline.

Important symbols/configuration:
- Public debug entry points: trap enable/disable/activate/deactivate, event raise/query, interrupt ingestion, wave launch controls, watchpoint control, exception query, device snapshot, runtime exception forwarding.
- Inline capability helpers:
  - `kfd_dbg_is_per_vmid_supported`
  - `kfd_dbg_is_rlc_restore_supported`
  - `kfd_dbg_has_cwsr_workaround`
  - `kfd_dbg_has_gws_support`
  - `kfd_dbg_has_ttmps_always_setup`

Dependencies:
- Pulls in `kfd_priv.h` and depends on `KFD_GC_VERSION`, `IP_VERSION`, firmware version fields, MES version bits, and `struct kfd_node`/`kfd_process_device`.

Integration role:
- Centralizes hardware/firmware gating logic so callers in `kfd_chardev.c`, `kfd_debug.c`, and likely other KFD subsystems use consistent feature decisions.
- The inline predicates directly shape ABI behavior, especially around debug availability and workaround requirements.

Risks:
- These feature predicates are effectively policy tables keyed by IP version and firmware revisions; missing updates for new ASICs will silently misclassify support.
- Because they are inline, any semantic change propagates broadly and can alter debug behavior without touching call sites.

Study notes:
- Read this header before `kfd_debug.c`; it explains why many runtime branches exist.
- `kfd_dbg_has_gws_support` and `kfd_dbg_has_ttmps_always_setup` are especially important for understanding queue/GWS/debug interactions.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_debugfs.c`
Purpose: exposes lightweight debugfs inspection/control endpoints for KFD, including global debug views and per-process PASID files.

Important symbols/configuration:
- Global setup/teardown: `kfd_debugfs_init`, `kfd_debugfs_fini`.
- File ops: `kfd_debugfs_fops`, `kfd_debugfs_hang_hws_fops`, `kfd_debugfs_pasid_fops`.
- Commands/views created under `debugfs/kfd`: `mqds`, `hqds`, `rls`, `hang_hws`, `mem_limit`, and `proc/<pid>/pasid_<gpuid>`.
- Per-process bookkeeping: `struct debugfs_proc_entry`, global `procs` list, `kfd_debugfs_add_process`, `kfd_debugfs_remove_process`.

Dependencies:
- Linux debugfs/seq_file/usercopy APIs.
- KFD core types plus external show/control callbacks such as `kfd_debugfs_mqds_by_process`, `kfd_debugfs_hqds_by_device`, `kfd_debugfs_rls_by_device`, `kfd_debugfs_hang_hws`, `kfd_debugfs_kfd_mem_limits`.

Integration role:
- Provides operational visibility and limited manual control outside the ioctl ABI.
- Per-process directories tie visible PASIDs back to KFD process/device state, which is useful when correlating debugfs, sysfs, and hardware behavior.

Risks:
- `mem_limit` is created with write-only permissions but uses `kfd_debugfs_fops`, which has no `.write`; this visible mode/ops pairing looks inconsistent.
- `hang_hws` exposes a disruptive control path by GPU ID; it is intentionally privileged by file mode but still hazardous.
- The global `procs` list is modified in `add_process` without visible locking here, while `remove_process` takes `kfd_processes_mutex`; synchronization depends on external calling context.

Study notes:
- This file is thin glue, not the implementation of the debug views themselves.
- The per-process PASID files are the clearest concrete output: `proc/<pid>/pasid_<gpuid>` reads back `pdd->pasid`.
