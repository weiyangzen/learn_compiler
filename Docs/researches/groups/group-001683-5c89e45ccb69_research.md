## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_capture.c`
- Purpose: builds per-platform GuC error-capture register lists, caches ADS input blobs, parses GuC capture-log output, and matches parsed capture nodes back to `intel_engine_coredump` instances.
- Important symbols: static register tables (`gen8_*`, `xe_lp_*`), `MAKE_REGLIST`, `guc_capture_get_device_reglist()`, ADS cache helpers (`intel_guc_capture_getlist*`), ring-parser helpers (`guc_capture_log_get_*`), prealloc node pool, and `intel_guc_capture_get_matching_node()`/`intel_guc_capture_print_engine_node()`.
- Dependencies/integration: consumes GuC log capture buffer via `intel_guc_log_*`, uses engine/class IDs from `intel_guc_fwif.h`, feeds i915 error-state printing/coredump flow, and conditionally exposes pretty-printing under `CONFIG_DRM_I915_CAPTURE_ERROR`.
- Risks/study notes: platform tables and steered-register expansion are ABI-sensitive; parsed lists are clipped to `max_mmio_per_node` and old outlist nodes can be stolen under pressure; `guc_capture_reg_to_str()` visibly ignores its `class` parameter and keys lookup by `id`, worth checking when studying non-render naming paths.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_capture.h`
- Purpose: public interface for GuC state-capture lifecycle, ADS list generation, runtime capture processing, node matching, and error-state printing.
- Important symbols: `intel_guc_capture_init/destroy/process`, ADS accessors (`getlist`, `getlistsize`, `getnullheader`), and node ownership helpers (`get_matching_node`, `free_node`, `is_matching_engine`).
- Integration/study notes: this header is intentionally thin; the concrete data structures stay private to `intel_guc_capture.c`, which keeps firmware-facing capture layout changes localized.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_ct.c`
- Purpose: implements GuC CTB command transport for H2G sends and G2H receives, including buffer allocation, registration, flow control, request/response fencing, event dispatch, and dead-CT diagnostics.
- Important symbols/config: fixed CTB layout sizes (`CTB_DESC_SIZE`, `CTB_H2G_BUFFER_SIZE`, `CTB_G2H_BUFFER_SIZE`), synchronous vs nonblocking send paths (`ct_send`, `ct_send_nb`), message parsing (`ct_read`, `ct_handle_hxg`), pending request tracking, tasklet/workqueue receive pipeline, and debug-only `CT_DEAD()` reporting.
- Dependencies/integration: sits between GuC firmware ABI (`intel_guc_fwif.h`) and higher-level handlers such as context reset, capture notification, crash/log flush, SLPC, and submission control; uses MMIO only for CT enable/disable and normal CTB traffic otherwise.
- Risks/study notes: concurrency is split across CTB spinlocks, request-list spinlock, tasklet, and worker; deadlock handling depends on space accounting and timely G2H release; `ct_deadlocked()` visibly initializes both `send` and `recv` descriptors from `ct->ctbs.send.desc`, which looks like a copy/paste hazard when interpreting diagnostics.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_ct.h`
- Purpose: defines the public CT transport state and API used by the rest of GuC support.
- Important symbols: `struct intel_guc_ct_buffer`, `struct intel_guc_ct`, lifecycle functions (`init`, `enable`, `disable`, `fini`), `intel_guc_ct_send()`, and send-flag helpers (`INTEL_GUC_CT_SEND_NB`, `MAKE_SEND_FLAGS`).
- Integration/study notes: the struct exposes synchronization topology directly: per-buffer spinlocks, request tracking lists, receive tasklet, waitqueue, stall timestamp, and optional debug-only lost-and-found/dead-CT state.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_debugfs.c`
- Purpose: registers GuC-oriented debugfs endpoints for status, registered contexts, SLPC info, and a pair of writable submission tuning knobs.
- Important symbols: `guc_info_show`, `guc_registered_contexts_show`, `guc_slpc_info_show`, and setters/getters for `sched_disable_delay_ms` and `sched_disable_gucid_threshold`.
- Dependencies/integration: fronts existing subsystems (`intel_guc_log`, CT, submission, ADS policy, SLPC) via `intel_gt_debugfs_register_files`; guarded by feature predicates like `intel_guc_is_supported()`, `intel_guc_submission_is_used()`, and `intel_guc_slpc_is_used()`.
- Risks/study notes: writable debugfs paths clamp values but otherwise directly mutate runtime submission state; this is operator-facing diagnostics/tuning code, not a stable userspace ABI.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_debugfs.h`
- Purpose: declaration-only header for registering GuC debugfs files.
- Important symbols: `intel_guc_debugfs_register(struct intel_guc *guc, struct dentry *root)`.
- Integration/study notes: all feature-specific debugfs details remain private to the `.c` file.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_fw.c`
- Purpose: uploads GuC firmware: programs pre-load shim registers, transfers RSA signature, DMA-loads microcode, polls boot status, and converts firmware/bootrom state into kernel error reporting.
- Important symbols/config: `guc_prepare_xfer()`, `guc_xfer_rsa*()`, `guc_load_done()`, `guc_wait_ucode()`, `intel_guc_fw_upload()`, and build-dependent `GUC_LOAD_RETRY_LIMIT`.
- Dependencies/integration: depends on `intel_uc_fw`, uncore MMIO register definitions, RPS frequency reads, and `intel_guc_print` for detailed failure telemetry; transitions firmware status to `RUNNING` or `LOAD_FAIL`.
- Risks/study notes: sequencing is hardware-sensitive and platform-version gated; timeout logic is intentionally generous because GT frequency can stall progress; status decoding is a key place to study when boot failures differ across IP versions.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_fw.h`
- Purpose: minimal public declaration for firmware upload.
- Important symbols: `intel_guc_fw_upload(struct intel_guc *guc)`.
- Integration/study notes: all firmware-transfer details remain encapsulated in the implementation.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_fwif.h`
- Purpose: central GuC firmware interface contract shared across the driver, collecting ABI includes, constants, bitfield helpers, engine-class maps, packed firmware-facing structs, log/capture definitions, and ADS layout.
- Important symbols/config: engine class conversions, `struct guc_ads`, `struct guc_mmio_reg`, `struct guc_log_buffer_state`, capture enums/classes, CT/SLPC-related constants, and numerous packed scheduling/policy descriptors.
- Dependencies/integration: included broadly by CT, capture, log, submission, and power-management code; ABI headers under `abi/` are the authoritative firmware message definitions.
- Risks/study notes: this header is binary-layout critical; `__packed` structs, enum values, and bit positions must stay aligned with GuC firmware; the static class-map arrays create per-translation-unit copies but keep lookup inline and cheap.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_hwconfig.c`
- Purpose: fetches the GuC HWConfig KLV blob, first discovering size via a zeroed query and then retrieving the payload into driver-owned memory.
- Important symbols: `__guc_action_get_hwconfig()`, `guc_hwconfig_discover_size()`, `guc_hwconfig_fill_buffer()`, platform gate `has_table()`, and public init/fini entry points on `intel_gt`.
- Dependencies/integration: uses MMIO GuC action transport, transient GGTT/VMA mapping for the transfer, and stores the opaque blob under `gt->info.hwconfig` for later consumers.
- Risks/study notes: support is explicitly gated to Alder Lake-P and IP `>= 12.55`; this file does not parse the blob, only transports it; `-ENXIO` is normalized to `-ENOENT` for “table unavailable”.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_log.c`
- Purpose: owns GuC log buffer sizing, allocation, relayfs plumbing, overflow accounting, flush/ack protocol, runtime verbosity control, and hex-dump support.
- Important symbols/config: per-build default sizes, section sizing helpers, combined log-buffer layout, relay callbacks, `intel_guc_check_log_buf_overflow()`, `intel_guc_log_create/destroy`, relay open/start/flush/close, and `intel_guc_log_dump()/info()`.
- Dependencies/integration: integrates with GuC actions, runtime PM, relayfs/debugfs, WC mappings and `i915_memcpy_from_wc`, and excludes capture logs from relay snapshots because capture is handled separately by `intel_guc_capture`.
- Risks/study notes: correctness depends on copying uncached shared state once and acknowledging flushes in order; relay buffer management is intentionally no-overwrite; visible semantics around `intel_guc_log_relay_created()` returning `buf_addr` are worth double-checking because that name suggests relay state while the value tracks base log mapping.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_log.h`
- Purpose: public state and API for GuC log management.
- Important symbols: log-level macros (`GUC_LOG_LEVEL_*`), section enum, `struct intel_guc_log`, relay operations, sizing helpers, and dump/info entry points.
- Integration/study notes: the struct makes the ownership model explicit: one combined VMA/WC map, a relay sub-structure with its own mutex/work item, and per-buffer overflow/flush stats keyed by `enum guc_log_buffer_type`.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_log_debugfs.c`
- Purpose: exposes GuC log dumps, load-error dumps, log-level control, and relay start/flush semantics through debugfs.
- Important symbols: dynamic dump-size estimators, `guc_log_dump_show`, `guc_load_err_log_dump_show`, `guc_log_level_fops`, and `guc_log_relay_fops` with “write `1` to start, anything else to flush”.
- Dependencies/integration: thin wrapper over `intel_guc_log_*`; gated by `intel_guc_is_supported()` and `intel_guc_is_ready()`; uses `DEFINE_INTEL_GT_DEBUGFS_ATTRIBUTE_WITH_SIZE` so seq buffers scale with mapped object size.
- Risks/study notes: dump-size math is approximate and guarded by `seq_has_overflowed()` warnings; relay open depends on the underlying `intel_guc_log_relay_open()` state model, so that path is worth tracing alongside `intel_guc_log_relay_created()` in the core log code.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_log_debugfs.h`
- Purpose: declaration-only header for registering GuC log debugfs files.
- Important symbols: `intel_guc_log_debugfs_register(struct intel_guc_log *log, struct dentry *root)`.
- Integration/study notes: keeps debugfs exposure separate from core log transport logic.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_print.h`
- Purpose: standardizes GuC-prefixed logging by wrapping GT-scoped print and warning helpers.
- Important symbols: `guc_err/warn/notice/info/dbg`, rate-limited variants, probe-error wrapper, and `guc_WARN*` macros.
- Dependencies/integration: depends on `guc_to_gt()` and GT print helpers; this is the logging façade used across all GuC subsystems in this subset.
- Risks/study notes: purely macro-based, so call-site context and side effects matter; the wrappers keep GuC logs consistent without owning any state.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_rc.c`
- Purpose: implements GuC RC ownership toggling, deciding whether firmware or host controls RC-related behavior.
- Important symbols: support/selection predicates, `guc_action_control_gucrc()`, shared helper `__guc_rc_control()`, and public `intel_guc_rc_enable()/disable()`.
- Dependencies/integration: tied to GuC submission readiness and Gen12+ support; issues `INTEL_GUC_ACTION_SETUP_PC_GUCRC` through normal GuC send path and logs mode changes.
- Risks/study notes: very small control surface; failure paths are mostly transport/feature gating, so this file is mainly a policy wrapper around a single firmware action.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_rc.h`
- Purpose: inline policy helpers and RC control declarations.
- Important symbols: `intel_guc_rc_is_supported/wanted/used` plus enable/disable prototypes.
- Integration/study notes: “used” is stricter than “supported”, requiring GuC submission to be active as well.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_reg.h`
- Purpose: MMIO register/bits definition header for GuC/HuC interaction, including status, scratch, DMA, doorbells, shim control, interrupts, and related helper structs.
- Important symbols/config: `GUC_STATUS`, `SOFT_SCRATCH`, `UOS_RSA_SCRATCH`, DMA registers/flags, CT/doorbell-enabling registers, interrupt-vector bits, and packed `struct guc_doorbell_info`.
- Dependencies/integration: used by firmware upload, interrupt routing, doorbell/CT setup, and low-level transport; all values here are hardware ABI, not driver policy.
- Risks/study notes: this header is a hardware contract; bit shifts/masks must match silicon exactly, and many fields are later decoded in logging/error paths.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_slpc.c`
- Purpose: implements GuC-managed SLPC frequency control: shared-memory setup, reset/query actions, min/max softlimits, temporary waitboost, power-profile control, strategy selection, and debug printing.
- Important symbols/config: support gating (`Gen12+` and GuC submission), `slpc_shared_data_reset()`, `slpc_reset()/query_task_state()`, frequency setters/getters, waitboost worker, RP value discovery, power/media strategy setters, and `intel_guc_slpc_enable()`.
- Dependencies/integration: depends on GuC CT send path, runtime PM, RPS caps/frequency conversion, SLPC shared-data ABI, and PM interrupt masking; exported state surfaces through debugfs/sysfs-adjacent control paths elsewhere.
- Risks/study notes: state changes mix cached software limits with live firmware state and async boost activity under `slpc->lock`; server-part handling special-cases “min=RPmax”; several setters normalize transport failures to `-EIO`, so study both user-visible and firmware-visible error paths together.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_slpc.h`
- Purpose: public SLPC API and lightweight capability predicates.
- Important symbols: `intel_guc_slpc_is_supported/wanted/used`, lifecycle functions, min/max/boost setters, state-printing, strategy/media/power-profile setters, and waiter management.
- Integration/study notes: the header exposes a broad control surface but keeps the shared-memory layout and internal synchronization private to the implementation and `slpc_types.h`.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_slpc_types.h`
- Purpose: concrete runtime state container for SLPC.
- Important symbols: `struct intel_guc_slpc` fields for GGTT-backed shared page, support/selection flags, fused/platform frequency caps, softlimits, power/media settings, boost bookkeeping, mutex, and work item; `SLPC_RESET_TIMEOUT_MS`.
- Integration/study notes: this struct is the bridge between firmware-facing shared memory and driver policy; the separate `num_waiters`/`boost_work` fields make the waitboost mechanism visible even without reading the implementation.
