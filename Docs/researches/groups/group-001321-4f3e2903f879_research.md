## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_connectors.c`
Purpose: DRM connector implementation for legacy/AtomBIOS-driven AMDGPU display paths. It owns hotplug handling, EDID/DDC probing, mode enumeration/validation, connector property updates, and connector object construction for VGA/DVI/HDMI/DP/eDP/LVDS.

Important symbols/configuration:
- `amdgpu_connector_hotplug()` retrains DP links on HPD changes when sink remains DP and DPCD/link training conditions require it.
- `amdgpu_connector_get_monitor_bpc()` derives sink bit depth from EDID/VBIOS/panel flags, clamps HDMI deep color by ASIC limits, TMDS clock limits, and module param `amdgpu_deep_color`.
- Detection paths are connector-specific: `*_lvds_detect`, `*_vga_detect`, `*_dvi_detect`, `*_dp_detect`.
- Mode sources are EDID/DDC, hardcoded BIOS EDID, native panel mode copies/CVT approximations, plus `amdgpu_connector_add_common_modes()` for scaled LCD modes.
- Property handlers: `amdgpu_connector_set_property()` and `amdgpu_connector_set_lcd_property()` update coherent mode, audio, dithering, underscan, load detect, and scaling.
- `amdgpu_connector_add()` is the main factory. It selects DRM connector funcs/helper funcs, attaches DRM properties, marks polling strategy, initializes AUX for DP-capable DDC buses, and records shared-DDC/router topology.

Dependencies:
- DRM core/helper APIs for connectors, modes, EDID, DP AUX, mode probing, and properties.
- AMDGPU display subsystems: AtomBIOS encoder/DP helpers, HPD sensing/polarity, I2C router/bus lookup, display DDC probing.
- Runtime PM around detect paths.

Integration role:
- Sits between DRM connector abstractions and AtomBIOS-era hardware details.
- Communicates monitor state to firmware scratch registers via `amdgpu_connector_update_scratch_regs()`.
- Supplies connector objects and behavior consumed by modesetting, hotplug work, and DP AUX registration.

Risks:
- Detection logic is heavily branchy around shared DDC, DP passive adapters, bridge encoders, and forced modes; regressions are easy when changing one connector class.
- Several paths depend on cached `use_digital`, `dp_sink_type`, and `native_mode`; stale state can skew encoder choice or mode validation.
- Repeated EDID free/reload and AUX/DDC switching must stay matched with router/bridge setup.

Study notes:
- Read `amdgpu_connector_add()` first; it defines the per-connector behavior matrix.
- Then trace one detection path end to end, especially DVI and DP, since they combine HPD, DDC, load detect, and bridge handling.
- HDMI bpc logic is a good summary of policy vs hardware-limit handling.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_connectors.h`
Purpose: public declarations for connector helpers used elsewhere in AMDGPU display code.

Important symbols/configuration:
- Exports `amdgpu_connector_hotplug`, `amdgpu_connector_get_monitor_bpc`, `amdgpu_connector_encoder_get_dp_bridge_encoder_id`, `amdgpu_connector_is_dp12_capable`, and `amdgpu_connector_add`.

Dependencies:
- Relies on `struct drm_connector`, `struct amdgpu_device`, `struct amdgpu_i2c_bus_rec`, `struct amdgpu_hpd`, and `struct amdgpu_router` from surrounding headers.

Integration role:
- Small API surface for display bring-up and DP capability queries.

Risks:
- Header shows this module is intentionally narrow; most connector behavior stays private to the `.c` file.

Study notes:
- Use it as an index of externally consumed connector entry points.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_cper.c`
Purpose: builds and stores CPER records for AMDGPU RAS/ACA error reporting, including fatal UE records, runtime CE/DE records, and bad-page-threshold records.

Important symbols/configuration:
- GUID constants map AMDGPU record classes to CPER notify/section types: `MCE`, `CMC`, `BOOT`, `CRASHDUMP`, `RUNTIME`.
- `amdgpu_cper_entry_fill_hdr()` populates CPER header metadata, timestamps, record/platform/creator IDs, severity, notify type, and record length.
- Section fillers: `amdgpu_cper_entry_fill_fatal_section`, `amdgpu_cper_entry_fill_runtime_section`, `amdgpu_cper_entry_fill_bad_page_threshold_section`.
- `amdgpu_cper_alloc_entry()` sizes allocations from macros in the header based on CPER type and section count.
- Record generators: `amdgpu_cper_generate_ue_record`, `amdgpu_cper_generate_bp_threshold_record`, `amdgpu_cper_generate_ce_records`.
- In-memory storage uses a pseudo ring via `amdgpu_cper_ring_write()` plus helper parsing `amdgpu_cper_is_hdr()` / `amdgpu_cper_ring_get_ent_sz()` to avoid splitting/overwriting records blindly.
- `amdgpu_cper_init()` enables the feature only for supported SR-IOV/RAS/ACA cases and initializes an `amdgpu_ring` with custom funcs.

Dependencies:
- CPER structures/macros from `amd_cper.h`, ACA bank data from `amdgpu_aca.h`, ring infrastructure from `amdgpu_ring`.
- Kernel time/date helpers and list iteration for bank lists.

Integration role:
- Bridges internal ACA/RAS events into standard CPER-formatted payloads and writes them into a ring buffer managed inside `adev->cper`.
- Enables later retrieval/consumption by firmware, RAS, or userspace-facing plumbing elsewhere.

Risks:
- On errors after allocation/fill, some paths return without freeing the allocated CPER buffer.
- `record_id` and other fixed-size string formatting intentionally truncate; any format change must preserve ABI expectations.
- Ring overwrite logic is subtle; correctness depends on CPER headers being detectable at wrap boundaries.
- `amdgpu_cper_fini()` resets `adev->cper.wptr`, while writes mostly use `ring_buf.wptr`; worth checking the owning struct layout elsewhere.

Study notes:
- Start with `amdgpu_cper_generate_ce_records()` to understand the CE/DE aggregation model.
- Then inspect the ring write path; it is custom and more important than the header filling mechanics.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_cper.h`
Purpose: type definitions, size/offset macros, and exported APIs for AMDGPU CPER support.

Important symbols/configuration:
- Size macros: `HDR_LEN`, `SEC_DESC_LEN`, `BOOT_SEC_LEN`, `FATAL_SEC_LEN`, `NONSTD_SEC_LEN`.
- Offset macros: `SEC_DESC_OFFSET`, `BOOT_SEC_OFFSET`, `FATAL_SEC_OFFSET`, `NONSTD_SEC_OFFSET`.
- `enum amdgpu_cper_type` distinguishes runtime, fatal, boot, and bad-page-threshold records.
- `struct amdgpu_cper` stores enable state, unique ID, accounting, a pointer ring placeholder array, `ring_buf`, and locks.

Dependencies:
- Includes `amd_cper.h` and `amdgpu_aca.h`.

Integration role:
- Defines the record layout contract shared by CPER creation code and any reader/owner of `adev->cper`.

Risks:
- `struct amdgpu_cper` contains both `wptr` and `ring_buf`; callers must be clear which write pointer is authoritative.
- Offset macros encode layout assumptions that must track struct definitions exactly.

Study notes:
- This header is the map for the pointer arithmetic in `amdgpu_cper.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_cs.c`
Purpose: main AMDGPU command submission path. It parses userspace CS chunks, resolves contexts/entities, validates BOs and VM mappings, patches IBs, synchronizes dependencies, submits scheduler jobs, and exposes wait/fence conversion ioctls.

Important symbols/configuration:
- Parser lifecycle: `amdgpu_cs_parser_init` → `amdgpu_cs_pass1` → `amdgpu_cs_pass2` → `amdgpu_cs_parser_bos` → `amdgpu_cs_patch_jobs` → `amdgpu_cs_vm_handling` → `amdgpu_cs_sync_rings` → `amdgpu_cs_submit`.
- Pass 1 copies chunk metadata/payloads from userspace and performs coarse validation. Supported chunk IDs visible here include IB, FENCE, BO_HANDLES, dependency/syncobj variants, and CP gfx shadow.
- Job grouping is entity-based and bounded by `AMDGPU_CS_GANG_SIZE`; SR-IOV VFs reject gang submissions over size 1.
- `amdgpu_cs_parser_bos()` handles BO list acquisition, HMM userptr page acquisition/validation, `drm_exec` reservation, VM validation, move throttling, and user fence BO setup.
- Move throttling is driven by `amdgpu_cs_get_threshold_for_moves()` and `amdgpu_cs_report_moved_bytes()`, using `adev->mm_stats`.
- `amdgpu_cs_patch_ibs()` parses or patches IB contents in place depending on ring capabilities.
- `amdgpu_cs_vm_handling()` updates moved BOs, PRT, CSA VA, PDEs, and syncs on VM update fences.
- Submission adds dependencies between gang jobs, attaches reservation fences to BOs, records the leader fence in the context, and signals syncobjs.
- Wait/fence ioctls: `amdgpu_cs_wait_ioctl`, `amdgpu_cs_wait_fences_ioctl`, `amdgpu_cs_fence_to_handle_ioctl`.
- `amdgpu_cs_find_mapping()` is a critical helper for IB patching; it validates mapping ownership and can force contiguous VRAM placement.

Dependencies:
- DRM scheduler, syncobj, dma-fence, TTM/BO reservation, HMM/userptr, VM manager, BO lists, and AMDGPU context/job/ring APIs.
- Userspace ABI structs from `drm/amdgpu_drm.h`.

Integration role:
- Core userspace GPU submission ABI entrypoint.
- Connects per-file VM/context state with scheduler jobs and residency management.
- Heavily coupled to `amdgpu_ctx`, `amdgpu_vm`, `amdgpu_job`, TTM, and scheduler code.

Risks:
- Many early-return paths rely on `amdgpu_cs_parser_fini()` or manual mutex unlocks; lock/fence/resource lifetime bugs are easy here.
- Userptr invalidation races are handled by restart with `-EAGAIN`; callers and future changes must preserve that behavior.
- Gang submission, explicit sync, and VM updates interact in nontrivial ways; changing one without the others can break ordering.
- `amdgpu_cs_find_mapping()` can force VRAM contiguous allocation during submit-time patching, which is expensive and failure-prone.

Study notes:
- Treat this as a pipeline, not a monolith.
- `pass1/pass2` separate userspace ABI validation from resource/sync realization.
- The BO/VM phases are where most residency and synchronization complexity lives.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_cs.h`
Purpose: shared types for the command submission parser and helper declarations.

Important symbols/configuration:
- `AMDGPU_CS_GANG_SIZE` is fixed at 4.
- `struct amdgpu_cs_chunk` stores copied chunk metadata/payload.
- `struct amdgpu_cs_post_dep` describes post-submit syncobj signaling state.
- `struct amdgpu_cs_parser` is the central state bag: device/file/context, chunks, entities/jobs, BO exec state, migration thresholds, user fence BO, post-deps, and sync accumulator.
- Declares `amdgpu_cs_find_mapping()`.

Dependencies:
- Pulls in `drm_exec`, `amdgpu_job`, `amdgpu_bo_list`, and `amdgpu_ring`.

Integration role:
- Defines the internal submission pipeline state shared across helper functions in `amdgpu_cs.c`.

Risks:
- Parser struct lifetime spans many subsystems; any new field typically needs explicit cleanup in `amdgpu_cs_parser_fini()`.

Study notes:
- Good companion while reading `amdgpu_cs.c`; nearly every function mutates a parser field.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_csa.c`
Purpose: manages a static CSA buffer and VM mapping used for graphics preemption/context save support, especially in SR-IOV paths.

Important symbols/configuration:
- `amdgpu_csa_vaddr()` returns the reserved virtual address base using `AMDGPU_VA_RESERVED_CSA_START()` and sign extension.
- `amdgpu_allocate_static_csa()` allocates a kernel BO, zeroes it, and stores `adev->virt.csa_cpu_addr`.
- `amdgpu_map_static_csa()` / `amdgpu_unmap_static_csa()` lock the VM PD and BO with `drm_exec`, then add/remove VA mappings with RWX PTEs.

Dependencies:
- AMDGPU BO/kernel allocation and VM map/unmap APIs.
- `drm_exec` for ww-mutex style reservation.

Integration role:
- Supplies the per-device static CSA backing store that command submission later references through `fpriv->csa_va` and shadow/CSA metadata.

Risks:
- `amdgpu_allocate_static_csa()` ignores the return code from `amdgpu_bo_create_kernel()` and infers failure from `*bo`; callers should assume the BO pointer is the real success signal.
- Mapping uses executable PTEs; changes here affect preemption and metadata ABI expectations.

Study notes:
- Small file; the main thing to understand is how it hands a reserved VA/BO pair to VM code.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_csa.h`
Purpose: declarations and the fixed CSA size constant.

Important symbols/configuration:
- `AMDGPU_CSA_SIZE` is `128 * 1024`.
- Declares allocation, free, map/unmap, and VA helper APIs.
- Declares `amdgpu_get_total_csa_size()` but that implementation is not shown in this subset.

Dependencies:
- Uses AMDGPU device/BO/VM types.

Integration role:
- Header contract for static CSA setup during VM initialization and teardown.

Risks:
- One declared API is not present here; avoid inferring its behavior from this subset.

Study notes:
- This header is mostly a minimal API surface around the `.c` implementation.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ctx.c`
Purpose: manages per-file GPU execution contexts, including entity creation, priority handling, stable pstate control, fence tracking, usage accounting, and context-related ioctls.

Important symbols/configuration:
- `amdgpu_ctx_num_entities[]` defines allowed ring counts per HW IP.
- Priority helpers: `amdgpu_ctx_priority_is_valid`, `amdgpu_ctx_to_drm_sched_prio`, `amdgpu_ctx_priority_permit`, `amdgpu_ctx_get_hw_prio`, `amdgpu_ctx_priority_override`.
- `amdgpu_ctx_init_entity()` lazily creates `drm_sched_entity` objects, selects schedulers, optionally disables load balancing for media engines, and installs the entity with `cmpxchg`.
- Fence accounting: `amdgpu_ctx_add_fence`, `amdgpu_ctx_get_fence`, `amdgpu_ctx_wait_prev_fence`, plus time accounting helpers.
- Stable pstate IOCTL support: `amdgpu_ctx_get_stable_pstate`, `amdgpu_ctx_set_stable_pstate`.
- Context lifecycle: `amdgpu_ctx_alloc`, `amdgpu_ctx_free`, `amdgpu_ctx_get`, `amdgpu_ctx_put`, `amdgpu_ctx_do_release`, `amdgpu_ctx_fini`.
- Query ioctls: `amdgpu_ctx_query` and `amdgpu_ctx_query2` surface reset, VRAM-lost, guilty, reset-in-progress, and RAS CE/UE flags.
- Manager ops: `amdgpu_ctx_mgr_init`, `amdgpu_ctx_mgr_entity_flush`, `amdgpu_ctx_mgr_usage`, `amdgpu_ctx_mgr_fini`.

Dependencies:
- DRM auth/master checks, DRM scheduler entities, AMDGPU VM generation, XCP scheduler selection, DPM performance control, RAS counters, and GPU reset state.

Integration role:
- Provides the context object referenced heavily by command submission.
- Encodes both software scheduling priority and hardware-ring priority routing.
- Tracks context reset/guilt state and per-IP time usage.

Risks:
- Lazy entity creation plus `cmpxchg` means duplicate temporary entities can be created and destroyed; changes must preserve race safety.
- Stable pstate ownership is globally serialized through `adev->pm.stable_pstate_ctx`; misordering can leave PM state pinned.
- Query2 deliberately returns cached RAS deltas and schedules delayed work rather than synchronous counts.

Study notes:
- The key mental model is: a context owns lazily created scheduler entities per IP/ring plus a ring-buffer of recent fences.
- Read `amdgpu_ctx_init_entity()` and `amdgpu_ctx_add_fence()` first; most later behavior builds on those.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ctx.h`
Purpose: context manager data structures and exported context APIs.

Important symbols/configuration:
- `AMDGPU_MAX_ENTITY_NUM` is 4.
- `struct amdgpu_ctx_entity` wraps `drm_sched_entity` plus sequence/fence history.
- `struct amdgpu_ctx` stores refcount, reset counters, priorities, stable pstate, guilt flag, preamble state, VM generation, RAS counters, manager pointer, and entity matrix.
- `struct amdgpu_ctx_mgr` owns the device, lock, IDR of handles, and per-IP time accounting.
- Exports getters, fence helpers, ioctl, priority override, manager init/fini/usage, and wait-prev-fence.

Dependencies:
- `amdgpu_ring.h` and kernel time/types.

Integration role:
- Structural contract used by CS submission, ioctl dispatch, and scheduler interaction.

Risks:
- The entity matrix dimensions are asymmetric: compile-time max is 4, but actual valid count per HW IP comes from `amdgpu_ctx_num_entities`.

Study notes:
- Useful to keep open while reading CS code because parser state stores `struct amdgpu_ctx *`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_debugfs.c`
Purpose: debugfs implementation for low-level AMDGPU inspection and control. It exposes MMIO/PCIe/SMC/DIDT register access, wave/GPR dumps, sensor reads, GFXOFF controls, IB preemption, forced clocks, VM info, ring tests, queue info, and blob exports.

Important symbols/configuration:
- Register access families: `amdgpu_debugfs_process_reg_op()` for legacy encoded offsets, `regs2` with ioctl-set bank state, PCIe/PCIe64, DIDT, and SMC read/write handlers.
- Wave/GPR inspection: `amdgpu_debugfs_wave_read`, `amdgpu_debugfs_gpr_read`, and `gprwave` helpers invoke `adev->gfx.funcs` callbacks after GRBM bank selection.
- `amdgpu_debugfs_gca_config_read()` emits a versioned DWORD array of GFX configuration fields; current emitted version is `5`.
- Power/sensor entries: `amdgpu_debugfs_sensor_read`, GFXOFF status/count/residency read/write helpers, `amdgpu_debugfs_sclk_set`.
- Scheduler/ring debug: `amdgpu_debugfs_test_ib_show`, `amdgpu_debugfs_ib_preempt()` and helpers for fence swapping/resubmission after IB preemption.
- Memory/VM debug: `amdgpu_debugfs_evict_vram`, `amdgpu_debugfs_evict_gtt`, `amdgpu_debugfs_vm_info_show`, per-file VM page-table info, user queue `mqd_info`.
- `amdgpu_debugfs_init()` wires everything into the DRM primary minor’s debugfs root and conditionally initializes many submodules.

Dependencies:
- Debugfs, seq_file, runtime PM, virtualization access gating, gfx bank selection helpers, DPM, TTM eviction, scheduler control, VM/task info, and many AMDGPU subsystems.

Integration role:
- Diagnostic/bring-up surface for developers and advanced operators.
- Acts as an integration hub for many smaller debugfs helpers elsewhere in the driver.

Risks:
- Many endpoints permit raw hardware register reads/writes; correctness depends on strict runtime PM, bank reset, mutex discipline, and virtualization access brackets.
- `amdgpu_debugfs_gfxoff_count_read()` handles `u64` values but increments `result`, `buf`, and `*pos` by 4 each loop, which looks inconsistent with 8-byte writes.
- Some error paths call `pm_runtime_put_autosuspend()` before all acquired locks/state are unwound; this file deserves careful auditing when modified.
- Debugfs is inherently privileged/debug-only, but bad changes can still destabilize hardware.

Study notes:
- `amdgpu_debugfs_init()` is the best map of exposed knobs.
- For register access, compare legacy `amdgpu_regs` offset encoding vs `amdgpu_regs2` ioctl-driven selection.
- Preemption debug helpers show how ring fences and pending jobs are manually recovered.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_debugfs.h`
Purpose: declarations for AMDGPU debugfs init hooks.

Important symbols/configuration:
- Declares module-level init helpers for regs, firmware, GEM, fence, MES event log, per-file VM debug, and per-queue userq debug.

Dependencies:
- Forward-declares `struct amdgpu_usermode_queue`.

Integration role:
- Thin interface used by other AMDGPU compilation units.

Risks:
- `amdgpu_debugfs_fini()` is declared here but not implemented in the provided subset.

Study notes:
- Only an API index; behavior lives in `amdgpu_debugfs.c` and other debugfs-related units.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_dev_coredump.c`
Purpose: produces a formatted devcoredump after GPU failures/resets, including device metadata, firmware versions, IP state, VM fault info, ring contents, and optionally IB contents.

Important symbols/configuration:
- `#ifndef CONFIG_DEV_COREDUMP` provides no-op stubs; real functionality is compiled only with devcoredump enabled.
- `hw_ip_names[]` maps internal HWIP indices to printable names.
- `amdgpu_devcoredump_fw_info()` prints firmware/feature versions across many IPs and VBIOS metadata from the Atom context.
- `amdgpu_devcoredump_format()` performs the heavy formatting work into a `drm_coredump_printer`, with a sizing pass when `buffer == NULL`.
- It records SoC/memory/GDS/HWIP/version info, discovery dump, firmware inventory, ring timed-out details, VM fault info, per-IP `print_ip_state`, ring buffer dumps, VRAM-lost status, and IB contents looked up through PASID/VM mappings.
- `amdgpu_coredump()` captures runtime state, ring snapshots, job PASID/IB metadata, timestamps, and queues deferred formatting work.
- `amdgpu_coredump_init()` / `amdgpu_coredump_fini()` manage the deferred work item lifecycle.

Dependencies:
- Linux devcoredump, generated kernel release, DRM printer helpers, discovery dump, VM lookup/task-info helpers, BO reserve/kmap paths, and job/ring state.

Integration role:
- Converts transient reset-time GPU state into a persistent userspace-readable `/sys/.../devcoredump/data` artifact.
- Decouples capture from formatting by offloading formatting to `system_unbound_wq`.

Risks:
- Formatting can be extremely large; size cap is `256 MiB`, and actual formatting traverses many subsystems.
- Sizing and formatting passes must remain structurally identical or offsets/output size will drift.
- IB content retrieval depends on BO accessibility and VM lookup at format time, not capture time; some post-reset state may be unavailable or stale.
- Global `adev->coredump` is intentionally single-flight; concurrent failures are dropped while work is busy.

Study notes:
- Understand the two-stage model: lightweight capture in `amdgpu_coredump()`, expensive string generation in worker context.
- The file is read-focused; it snapshots pointers/metadata first, then re-queries some live objects during formatting.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_dev_coredump.h`
Purpose: public declarations and data structures for AMDGPU devcoredump support.

Important symbols/configuration:
- `AMDGPU_COREDUMP_VERSION` is `"1"` when enabled.
- `struct amdgpu_coredump_ring` stores per-ring `rptr`, `wptr`, ring index, and offset into the flattened ring DWORD dump.
- `struct amdgpu_coredump_ib_info` stores IB GPU address and size.
- `struct amdgpu_coredump_info` is the captured coredump object: device pointer, task info, timestamp, flags, optional timed-out ring, ring snapshots, formatted text cache, PASID, and trailing IB metadata array.

Dependencies:
- Includes `amdgpu.h`; most structs are only meaningful when `CONFIG_DEV_COREDUMP` is enabled.

Integration role:
- Shared schema between capture, formatting, and devcoredump read/free callbacks.

Risks:
- Flexible array member `ibs[] __counted_by(num_ibs)` makes allocation size correctness important at capture time.

Study notes:
- This header cleanly shows what is captured immediately versus reconstructed later.
