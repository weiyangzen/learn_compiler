## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_submission.c`
- Purpose: core i915 GuC submission backend. It owns context registration/deregistration, GuC ID allocation, H2G/G2H scheduling protocol, request dequeue/submit, multi-LRC/parallel submission, reset recovery, engine busyness accounting, TLB invalidation, debug dumping, and engine/context ops wiring.
- Key state/config: `ce->guc_state.sched_state` bitfield encodes lifecycle (`REGISTERED`, `ENABLED`, pending enable/disable, destroyed, banned, blocked count, closed). `guc->submission_state` tracks global GuC IDs, destroyed contexts, thresholds/delays (`SCHED_DISABLE_DELAY_MS`, `sched_disable_gucid_threshold`). Submission API version switches behavior (`v69` descriptor pool vs `v70` registration/policy KLVs).
- Important symbols: `guc_request_alloc()` pins GuC IDs and forces registration before request use; `guc_submit_request()` chooses fast-path vs tasklet queue; `guc_dequeue_one_context()` merges queued requests and performs register -> move tail/WQ append -> submit; `try_context_registration()` handles initial register or GuC-ID stealing/deregister handoff; `intel_guc_submission_reset_prepare/reset/reset_finish()` scrub state around GT reset.
- Multi-LRC specifics: parent/child contexts use a reserved `parent_scratch` layout with process/WQ descriptors and cacheline-padded go/join semaphores. `emit_bb_start_*` and `emit_fini_breadcrumb_*` override batch start/breadcrumb emission to enforce safe preemption windows across parent/child batches.
- Dependencies: tightly coupled to `intel_context`, `i915_request`, `i915_sched_engine`, GuC CT transport, GT PM/runtime PM, xarray/IDA/bitmap allocators, ring/LRC helpers, breadcrumbs, reset/error capture, and GuC firmware action IDs. ABI/tooling relevance is high: action payload formats, descriptor layout, scratch/WQ offsets, and scheduling policy KLVs must match firmware expectations.
- Integration role: installed per engine via `intel_guc_submission_setup()`, which replaces engine vfuncs, IRQ handling, request alloc/submit paths, and shares a single GuC sched_engine across engines. `intel_uc.c` later enables/disables the runtime backend.
- Risks: concurrency is the dominant hazard. Comments define strict lock ordering (`sched_engine->lock -> ce->guc_state.lock`, `submission_state.lock -> ce->guc_state.lock`), and reset races are explicitly handled by disabling submission before state scrubbing. Lost G2H messages, GuC-ID stealing, delayed disable work, and async context destruction are all failure-prone areas.
- Study notes: trace the normal lifecycle as `guc_request_alloc()` -> `try_context_registration()` -> `guc_submit_request()` -> G2H completions (`intel_guc_sched_done_process_msg`, `intel_guc_deregister_done_process_msg`). Then separately study reset path and multi-LRC path; they are the most nontrivial control-flow branches.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_submission.h`
- Purpose: public interface for the GuC submission backend plus a few capability helpers.
- Important exports: init/enable/disable/fini, per-engine setup, debug printers, busyness park/unpark, pending-message wait, flush work, and `intel_guc_virtual_engine_has_heartbeat()`.
- Configuration surface: inline helpers define `supported`, `wanted`, and `used` in terms of `guc->submission_supported`, `guc->submission_selected`, and overall GuC usage.
- Dependencies: depends only on `intel_guc.h` and forward declarations; `intel_uc.h` uses these helpers to express higher-level uC policy.
- Integration role: this is the boundary `intel_uc.c` and engine setup code use to manage submission mode.
- Risk/study note: header intentionally exposes policy/state only indirectly; most behavior is hidden in the `.c`, so review inline “wanted/used” semantics when analyzing enablement bugs.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_huc.c`
- Purpose: HuC runtime management and authentication orchestration. It handles platform-specific auth state tracking, delayed GSC/MEI/PXP load coordination, status checks, and user-visible load-state reporting.
- Key configuration: delayed-load timeouts `GSC_INIT_TIMEOUT_MS` and `PXP_INIT_TIMEOUT_MS`; auth modes `INTEL_HUC_AUTH_BY_GUC` vs `INTEL_HUC_AUTH_BY_GSC`; per-platform status register selection in `intel_huc_init_early()`.
- Important symbols: `intel_huc_init_early()` initializes firmware state and register definitions; `intel_huc_init()` checks whether hardware expects GSC vs DMA load and allocates `heci_pkt` for GSCCS auth paths; `intel_huc_auth()` dispatches GuC or GSCCS auth; `intel_huc_wait_for_auth_complete()` polls status with retry logging; `intel_huc_update_auth_status()` starts delayed waiting for GSC-authenticated firmware.
- Dependencies: uses runtime PM/MMIO access, GuC auth entrypoint (`intel_guc_auth_huc`), GSCCS auth helper (`intel_huc_fw_auth_via_gsccs`), PXP/MEI notifier flow, RPS frequency reads for timeout diagnostics, and `intel_uc_fw` state machine helpers.
- Integration role: sits under `intel_uc.c` as the HuC portion of uC bring-up. Its delayed-load fence is meant to stall user submissions until late GSC/PXP-based authentication completes.
- Risks: platform matrix is complex. The logic branches on graphics generation, DG2 vs MTL+, presence of GSC headers, MEI module availability, and whether full vs partial auth is expected. Timer/notifier races and resume/suspend transitions are explicitly managed and are likely regression hotspots.
- Study notes: read `check_huc_loading_mode()` first to understand expected load/auth path, then `intel_huc_update_auth_status()` plus delayed-load helpers to see how asynchronous GSC authentication is surfaced.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_huc.h`
- Purpose: HuC state definition and public API.
- Important types: `enum intel_huc_delayed_load_status`, `enum intel_huc_authentication_type`, and `struct intel_huc` holding firmware object, per-auth status registers/masks, delayed-load fence/timer/notifier, GSCCS packet VMA, and `loaded_via_gsc`.
- Important helpers: `intel_huc_is_supported/wanted/used`, `intel_huc_is_loaded_by_gsc`, and `intel_huc_wait_required()`.
- Dependencies: pulls in firmware abstractions (`intel_uc_fw.h`, `intel_huc_fw.h`), SW fence support, notifier/timer headers, and MMIO register definitions.
- Integration role: consumed by `intel_uc`, HuC firmware helpers, and debugfs/status code.
- Risk/study note: `intel_huc_wait_required()` is the key contract for callers that must block on asynchronous GSC auth; the delayed-load fence semantics matter more than raw firmware status.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_huc_debugfs.c`
- Purpose: registers a single debugfs view for HuC load status.
- Important symbols: `huc_info_show()` emits `intel_huc_load_status()`, and `intel_huc_debugfs_register()` wires `huc_info` into GT debugfs only when HuC is supported.
- Dependencies: debugfs/seq_file printer helpers plus `intel_huc_load_status()`.
- Integration role: leaf diagnostic UI under the GT debugfs tree.
- Risks/study note: minimal logic; failures are mostly absence-of-support cases rather than synchronization complexity.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_huc_debugfs.h`
- Purpose: tiny declaration header for HuC debugfs registration.
- Dependencies: forward declarations only.
- Integration role: allows `intel_uc_debugfs.c` to register the HuC subtree without pulling full HuC internals.
- Study note: no policy here; purely linkage surface.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_huc_fw.c`
- Purpose: HuC firmware-format handling and firmware load/auth transport helpers. Covers GSCCS/PXP auth messaging, GSC-enabled binary parsing, GSC load/auth, and DMA upload.
- Important symbols: `intel_huc_fw_auth_via_gsccs()` builds `mtl_huc_auth_msg_in/out` in a GGTT-backed packet buffer and polls for multipart GSC replies; `intel_huc_fw_get_binary_info()` parses GSC CPD headers to extract HuC version metadata and optional legacy `huc_fw` DMA offset; `intel_huc_fw_load_and_auth_via_gsc()` delegates to PXP-mediated load/auth; `intel_huc_fw_upload()` is the legacy DMA uploader.
- ABI/binary-tooling relevance: high. The file hardcodes message structures sent to GSC/PXP and parses binary container layout (`intel_gsc_cpd_header_v2`, `intel_gsc_cpd_entry`, CSS header validation). This is where firmware packaging details enter driver control flow.
- Dependencies: GSC transport helpers, PXP HuC load path, GGTT/VMA mapping, firmware object metadata (`vma_res.start`, `obj->base.size`), and Intel GSC header definitions.
- Integration role: backend used by `intel_huc.c` during both init and auth. It bridges firmware blobs and the hardware-specific auth transports.
- Risks: malformed or mismatched firmware blobs are explicitly handled, but parsing and message-size validation are fragile by nature. The GSCCS auth loop retries on `GSC_OUTFLAG_MSG_PENDING`; wrong buffer sizing or protocol skew would break authentication.
- Study notes: the most useful flow is `intel_huc_fw_get_binary_info()` for firmware format expectations, then `intel_huc_fw_auth_via_gsccs()` for on-wire auth behavior.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_huc_fw.h`
- Purpose: declarations for HuC firmware upload/auth/parse helpers.
- Important exports: `intel_huc_fw_load_and_auth_via_gsc`, `intel_huc_fw_auth_via_gsccs`, `intel_huc_fw_upload`, and `intel_huc_fw_get_binary_info`.
- Integration role: separates transport/binary parsing from higher-level HuC lifecycle in `intel_huc.c`.
- Study note: the API surface makes the split between “load/auth transport” and “runtime HuC state” explicit.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_huc_print.h`
- Purpose: HuC-scoped logging macros layered on GT logging.
- Important symbols: `huc_err`, `huc_warn`, `huc_notice`, `huc_info`, `huc_dbg`, `huc_probe_error`, all prefixed with `HuC:`.
- Dependencies: `huc_to_gt()` and GT print helpers.
- Integration role: keeps HuC logging consistent with GuC/GT logging style.
- Study note: no runtime logic, but useful when tracing HuC control flow through logs.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_uc.c`
- Purpose: top-level orchestrator for Intel uC features on a GT: default policy selection, firmware fetch/init/fini, hardware bring-up, communication enable/disable, reset/suspend/resume handling, and feature composition across GuC, HuC, and GSC uC.
- Key configuration: `uc_expand_default_options()` derives default `enable_guc` policy by platform; `__confirm_options()` logs and validates requested modes. WOPCM programming in `uc_init_wopcm()` is a hard prerequisite for GuC/HuC load.
- Important symbols: `intel_uc_init_early()` chooses `uc_ops_on` vs `uc_ops_off`; `__uc_init_hw()` is the main load path: WOPCM init, GuC reset, HuC upload, ADS/params, GuC upload, CT comms enable, HuC auth/update, GuC submission enable, optional SLPC enable; `intel_uc_reset_prepare/reset/reset_finish()` delegate reset handling into GuC submission and uC sanitization.
- Dependencies: directly coordinates GuC CT, GuC submission, SLPC, ADS, GSC uC, HuC auth, RPS frequency/power limit helpers, runtime PM, IRQ handling, and firmware fetch/mapping helpers.
- Integration role: central state machine for the entire `gt/uc` subsystem. Other files expose feature-specific pieces; this file decides when they run and in which order.
- Risks: order-of-operations is critical. Examples visible here: HuC must upload before GuC; communication must be enabled before processing deferred MMIO messages; runtime suspend waits for outstanding submission G2H before CT teardown; reset path sanitizes both uC state and submission state. Error handling intentionally keeps KMS alive while disabling advanced uC features.
- Study notes: start with `uc_expand_default_options()`, then `__uc_init()`, then `__uc_init_hw()`. After that, study `guc_enable_communication()`/`guc_disable_communication()` and reset/suspend paths; those define the subsystem’s lifecycle boundaries.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_uc.h`
- Purpose: shared Intel uC container and operations interface.
- Important types: `struct intel_uc_ops` declares optional lifecycle hooks; `struct intel_uc` embeds `gsc`, `guc`, `huc`, cached failed-load log, and reset/firmware-table flags.
- Important helpers: generated state checkers (`intel_uc_supports_*`, `wants_*`, `uses_*`) for GuC, HuC, submission, SLPC, RC, and GSC uC; thin wrappers dispatch ops hooks (`intel_uc_init_hw()`, `intel_uc_fini()`, etc.).
- Dependencies: aggregates multiple subsystem headers and `i915_params.h`.
- Integration role: common umbrella abstraction used by GT/driver code to interact with all microcontroller-backed features uniformly.
- Risks/study note: “wanted” vs “used” is semantically important and intentionally distinct; many policy decisions in `intel_uc.c` depend on that separation.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_uc_debugfs.c`
- Purpose: top-level debugfs registration for the `uc` subtree and an aggregate usage view.
- Important symbols: `uc_usage_show()` prints supported/wanted/used triplets for GuC, HuC, and GuC submission; `intel_uc_debugfs_register()` creates `uc/`, stores the root in `uc->guc.dbgfs_node`, and delegates sub-registration to GSC, GuC, and HuC debugfs helpers.
- Dependencies: debugfs helpers plus each subsystem’s debugfs registration function.
- Integration role: user-facing diagnostics entrypoint for the whole uC stack.
- Risks/study note: small file, but `supported/wanted/used` output is a quick way to validate higher-level enablement logic from `intel_uc.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_uc_debugfs.h`
- Purpose: declaration header for registering the `uc` debugfs subtree.
- Dependencies: forward declarations only.
- Integration role: minimal linkage surface from GT debugfs code into the uC diagnostics layer.
- Study note: no logic; included for completeness of the debugfs integration boundary.
