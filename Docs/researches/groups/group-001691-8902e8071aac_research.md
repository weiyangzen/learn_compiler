## `sources/bpf-next/drivers/gpu/drm/i915/i915_perf.c`
- Purpose: main i915 OA/perf stream implementation. It validates `DRM_I915_PERF_OPEN` properties, owns stream lifecycle, programs OA/OAG/OAM hardware, manages the GPU-written circular OA buffer, exposes read/poll/ioctl file operations, and supports dynamic OA config add/remove/query plumbing.
- Important symbols/configuration: `OA_BUFFER_SIZE` fixed at 16 MiB; `oa_formats[]` maps UAPI OA formats to HW format IDs, sizes, OA type, and header width; `struct perf_open_properties` accumulates validated open properties; generation-specific `perf->ops` select enable/disable/read/tail-read logic; sysctls `i915_perf_stream_paranoid` and `i915_oa_max_sample_rate` gate privilege and sampling rate.
- Buffer/data path: `oa_buffer_check_unlocked()` is the central tail-race workaround, aging the HW tail and scanning backward for nonzero report id/timestamp before exposing data. `gen7_append_oa_reports()` / `gen8_append_oa_reports()` copy reports to userspace, clear consumed reports, and update OA head MMIO. `gen7_oa_read()` / `gen8_oa_read()` prepend loss/overflow status records.
- Context/filtering path: `oa_get_render_ctx_id()` pins a render context and computes a stable context identifier across execlists/GuC/Gen12 variants; Gen8+ filtering is mostly CPU-side by inspecting report context IDs and selectively squashing other-context IDs before userspace sees them. Gen12 adds OAR context programming with `gen12_configure_oar_context()`.
- Config programming: user OA configs are validated against generation-specific MMIO allowlists (`gen7_is_valid_b_counter_addr`, `gen12_is_valid_mux_addr`, etc.), stored in `metrics_idr`, exported under sysfs `metrics/`, and emitted via GPU batch buffers (`emit_oa_config()`). `alloc_noa_wait()` builds a GGTT batch that waits on timestamp deltas so NOA programming settles before continuing.
- Dependencies/integration: tightly coupled to GEM/VMA allocation, GGTT pinning, `intel_uncore` MMIO, engine PM/forcewake, execlists/GuC submission, LRC context images, sysctl, sysfs, DRM anon inode file ops, and UAPI structs from `i915_drm.h`.
- Risks: heavy generation-specific branching makes regressions easy; OA tail race handling depends on assumptions about report write ordering and zeroed memory; multiple contexts/locks (`stream->lock`, `oa_buffer.ptr_lock`, `gt->perf.lock`, `metrics_lock`) make ordering important; reconfiguration is security-sensitive because bad register allowlists or context-ID handling could leak system-wide metrics.
- Study notes: trace stream creation through `read_properties_unlocked()` → `i915_perf_open_ioctl_locked()` → `i915_oa_stream_init()` → generation-specific `enable_metric_set`/`oa_enable`. For read path, follow `i915_perf_read()` → `i915_oa_read()` → `genX_oa_read()` → `genX_append_oa_reports()`.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_perf.h`
- Purpose: public internal header for the i915 perf subsystem.
- Important symbols: lifecycle APIs `i915_perf_init/fini/register/unregister`, IOCTL entrypoints `i915_perf_open_ioctl`, `i915_perf_add_config_ioctl`, `i915_perf_remove_config_ioctl`, context init hook `i915_oa_init_reg_state()`, and OA config ref helpers `i915_oa_config_get/put`.
- Dependencies/integration: includes `i915_perf_types.h`, exposes `struct i915_oa_config` refcount handling via `kref`, and is used by other i915 compilation units that need perf entrypoints or OA config lookup.
- Risks: header is thin, but inline `i915_oa_config_get()` depends on callers respecting object lifetime/RCU rules established in `i915_perf.c`.
- Study notes: pair this with `i915_perf_types.h` for structure layout and with `i915_perf.c` for behavior; this file is mostly the subsystem’s internal API surface.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_perf_oa_regs.h`
- Purpose: MMIO register and bitfield definitions for Gen7/Gen8/Gen12 OA, OAG, and OAM units.
- Important symbols/configuration: control/status registers like `GEN7_OACONTROL`, `GEN8_OACONTROL`, `GEN12_OAG_OACONTROL`; buffer/head/tail registers; timer-enable/format-shift bits; OAM offset-based macros such as `GEN12_OAM_HEAD_POINTER(base)`.
- Dependencies/integration: consumed directly by `i915_perf.c` when programming or decoding OA/OAG/OAM units and when building generation-specific `i915_perf_regs`.
- Risks: these constants are ABI-to-hardware critical; wrong offsets or masks would misprogram performance units or corrupt report handling. Several macros encode register layout assumptions that `i915_perf.c` relies on for format shift and status-bit semantics.
- Study notes: useful to read alongside `struct i915_perf_regs` in `i915_perf_types.h` and the enable/disable/init functions in `i915_perf.c` to see which subsets are used on each generation.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_perf_types.h`
- Purpose: type definitions for the i915 perf subsystem: OA config/state objects, stream state, per-generation ops tables, OA register-group descriptors, and per-GT grouping.
- Important symbols: `struct i915_perf_stream` is the core runtime object; `struct i915_oa_ops` abstracts generation-specific callbacks; `struct i915_perf_group` binds engines to an OA register block/type; `struct i915_perf` holds global metrics IDR, format mask, ratelimit state, and selected ops.
- Configuration details: `enum oa_type` distinguishes `TYPE_OAG` vs `TYPE_OAM`; `struct i915_oa_format` carries report `format`, `size`, `type`, and header width; `FORMAT_MASK_SIZE` sizes the supported-format bitmap.
- Dependencies/integration: includes engine, SSEU, uncore, waitqueue, hrtimer, sysfs, and UAPI perf/query types; nearly every function in `i915_perf.c` manipulates one of these structures.
- Risks: object lifetime is nontrivial: `i915_oa_config` mixes `kref` and `rcu_head`, streams hold GGTT mappings, wait queues, timers, and pinned contexts. `i915_perf_stream.oa_buffer` comments describe concurrency expectations that readers/writers must obey.
- Study notes: start here to understand subsystem shape before reading `i915_perf.c`; the comments on `i915_perf_stream_ops`, `i915_perf_stream`, and `i915_oa_ops` are a compact architectural map.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_pmu.c`
- Purpose: Linux perf PMU integration for i915 engine/frequency/RC6/interrupt metrics, separate from the OA stream interface.
- Important symbols/configuration: internal sampling timer runs at `FREQUENCY` 200 Hz; config decoding helpers split perf `attr.config` into GT, engine class/instance, and sample kind; `pmu_needs_timer()` decides whether the hrtimer must run; `i915_query_funcs` is unrelated here.
- Data collection path: engine events use direct MMIO sampling (`gen2_engine_sample`, `gen3_engine_sample`) unless busy stats exist; frequency events sample RPS state; RC6 uses residency counters when awake and a time-based approximation when runtime-suspended (`get_rc6()` with `sleep_last`); `i915_sample()` advances all enabled timer-based counters.
- Perf-core integration: `i915_pmu_event_init/add/start/stop/read/del` implement `struct pmu` callbacks; `create_event_attributes()` publishes perf sysfs event names like `actual-frequency`, `rc6-residency`, and per-engine `rcs0-busy`-style counters.
- Dependencies/integration: uses runtime PM, GT/engine PM helpers, RPS, RC6, engine stats, perf core registration, sysfs attribute helpers, and UAPI PMU config encodings from `i915_drm.h`.
- Risks: accuracy depends on periodic sampling for several counters; parked-GT RC6 reporting is approximate; exclusive MMIO access on Gen7 avoids cache-line hazards, so changing that logic is risky; enable-mask/reference-count bookkeeping must stay consistent across multiple perf listeners.
- Study notes: distinguish this subsystem from `i915_perf.c`: PMU is perf-core-facing and counter-oriented, OA is DRM FD stream-oriented and report-buffer-oriented. Follow `i915_pmu_register()` for discovery surface, then `i915_pmu_event_read()` for read semantics.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_pmu.h`
- Purpose: declarations and type definitions for the i915 PMU subsystem.
- Important symbols: tracked-event enums (`__I915_PMU_*_ENABLED`), sampler slots (`__I915_SAMPLE_*`), `I915_PMU_MASK_BITS`, `struct i915_pmu_sample`, and the main `struct i915_pmu` holding perf registration state, enable masks, timer, samples, and sysfs attribute backing storage.
- Dependencies/integration: included by driver code that registers/unregisters PMU support or notifies GT park/unpark transitions; stubs compile out behavior when `CONFIG_PERF_EVENTS` is disabled.
- Risks: fixed `I915_PMU_MAX_GT` and mask sizing are compile-time assumptions shared with config decoding in `i915_pmu.c`; any GT-count expansion would need coordinated updates.
- Study notes: read together with `i915_pmu.c`; this header mainly captures PMU state layout and feature gating.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_priolist_types.h`
- Purpose: priority constants and node type for request priority queues.
- Important symbols: sentinel priorities `I915_PRIORITY_MIN/NORMAL/MAX`, special priorities `I915_PRIORITY_HEARTBEAT`, `I915_PRIORITY_DISPLAY`, `I915_PRIORITY_UNPREEMPTABLE`, and `I915_PRIORITY_BARRIER`; `struct i915_priolist` combines a request list with an rbtree node and integer priority.
- Integration role: the `I915_PRIORITY_UNPREEMPTABLE` comment is directly relevant to perf queries, stating that requests containing performance queries must not be preempted and are treated as effectively max priority once in execlist ports.
- Risks: these constants encode scheduler policy boundaries; changing them affects fairness and preemption semantics far beyond perf.
- Study notes: this file is type-only, but the perf-related comment explains why some OA/query work needs no-preempt behavior.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_ptr_util.h`
- Purpose: pointer-bit packing/unpacking utilities and a sparse-friendly `container_of_user`.
- Important symbols: `ptr_mask_bits`, `ptr_unmask_bits`, `ptr_pack_bits`, `ptr_unpack_bits`, `page_*` variants, `ptr_inc/ptr_dec`, `ptrdiff()`, `u64_to_ptr(T, x)`, and `container_of_user`.
- Dependencies/integration: relies on kernel bit helpers, `typecheck`, `typeof_member`, `offsetof`, and `GEM_BUG_ON`; broadly reusable utility header rather than perf-specific code.
- Risks: macros assume low address bits are available for tagging and use raw integer casts; misuse on misaligned pointers or with wrong bit counts will silently corrupt values. `u64_to_ptr` is intentionally explicit about source type but still trusts the numeric value.
- Study notes: useful when reading i915 code that stores tags in pointer low bits or needs `__user` container extraction without upsetting sparse.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_pvinfo.h`
- Purpose: virtualization/shared-page definitions for guest/host communication around vGT/pvinfo.
- Important symbols/configuration: fixed MMIO page location `VGT_PVINFO_PAGE`, `VGT_MAGIC`, protocol version, guest-to-vGPU notification enum `vgt_g2v_type`, capability bits like `VGT_CAPS_FULL_PPGTT`, and packed shared structure `struct vgt_if`.
- Integration role: maps a one-page shared ABI in MMIO space, including ballooned resource windows, display ownership readiness, PDP values, and execlist context descriptors.
- Risks: this is binary layout code. `struct vgt_if` is `__packed`, offset-sensitive, and coupled to host-side emulation; even small field changes would break guest/host ABI. Comments indicate reserved/padded regions that must remain stable.
- Study notes: treat as an ABI description, not ordinary internal state. `vgtif_offset()` and `vgtif_reg()` show how fields become MMIO offsets.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_query.c`
- Purpose: implements `DRM_IOCTL_I915_QUERY`, returning structured capability/configuration blobs to userspace.
- Important symbols: `copy_query_item()` handles size negotiation and user-header validation; query handlers include topology (`query_topology_info`, `query_geometry_subslices`), engines (`query_engine_info`), OA perf configs (`query_perf_config*`), memory regions (`query_memregion_info`), hwconfig blob, and GuC submission version.
- OA/perf integration: perf-config queries read from `perf->metrics_idr`, support lookup by UUID or config ID, can return just register counts or full register/value arrays, and use `i915_perf_get_oa_config()` refcount helpers.
- Security/robustness details: heavy bounds and flag validation; `array_index_nospec()` is used on query dispatch and elsewhere; perf-config queries reject undersized buffers and preserve query-by-length semantics by writing back `item.length` with required size or error.
- Dependencies/integration: relies on SSEU topology helpers, engine enumeration, memory region inventory, GT hwconfig storage, GuC submission metadata, and UAPI query structs in `i915_drm.h`.
- Risks: user-pointer marshalling is dense and easy to get wrong; mixed “size negotiation” vs “copy full payload” semantics require careful callers; perf-config list building reallocates while racing against dynamic config changes and compensates by retrying until stable.
- Study notes: begin with `i915_query_ioctl()` dispatch, then inspect individual handlers. `query_perf_config_data()` is the closest link to the OA configuration machinery in `i915_perf.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/i915_query.h`
- Purpose: declaration header for the i915 query ioctl entrypoint.
- Important symbols: single prototype `i915_query_ioctl(struct drm_device *dev, void *data, struct drm_file *file)`.
- Dependencies/integration: included by ioctl-registration code elsewhere in i915; pairs with `i915_query.c`.
- Risks: none in this file itself; it is just the internal interface declaration.
- Study notes: use as a signpost only; all substantive behavior lives in `i915_query.c`.
