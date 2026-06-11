## `sources/bpf-next/drivers/gpu/drm/i915/intel_runtime_pm.c`
- Purpose: implements i915 device-level runtime PM reference management, wrapping Linux `pm_runtime_*` with i915-specific wakeref accounting, debug tracking, and display-facing adapters.
- Important symbols: `intel_runtime_pm_get*()`/`put*()` variants, `intel_runtime_pm_enable()/disable()`, `intel_runtime_pm_init_early()`, `i915_display_rpm_interface`, and debug-only tracker helpers gated by `CONFIG_DRM_I915_DEBUG_RUNTIME_PM`.
- Dependencies/integration: depends on `pm_runtime`, `drm_WARN*`, `intel_wakeref` tracking, and is the bridge used by display code via `intel_display_rpm_interface`; also initializes `userfault_wakeref` and LMEM userfault list state.
- Risks/study notes: wakeref count packs raw refs and wakelock refs into one atomic with `INTEL_RPM_WAKELOCK_BIAS`; mismatched raw vs checked puts can hide leaks. `intel_runtime_pm_get_noresume()` assumes an existing active/raw ref. `enable()` intentionally disables direct-complete and has special handling for `!rpm->available` and dGPU autosuspend.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_runtime_pm.h`
- Purpose: declares `struct intel_runtime_pm`, inline assertions/helpers, and the public runtime-PM API used across i915.
- Important symbols/config: `wakeref_count` bit layout (`INTEL_RPM_WAKELOCK_SHIFT`, `INTEL_RPM_WAKELOCK_BIAS`), assert helpers, `disable_rpm_wakeref_asserts()/enable_rpm_wakeref_asserts()`, and `with_intel_runtime_pm*` loop macros.
- Dependencies/integration: depends on `intel_wakeref.h`, Linux `pm_runtime`, optional debug tracker state under `CONFIG_DRM_I915_DEBUG_RUNTIME_PM`, and exports `i915_display_rpm_interface`.
- Risks/study notes: assert-disabling mutates the same shared packed counter used for real refs, so symmetry matters. LMEM userfault comments document a lock ordering rule: runtime PM first, then `lmem_userfault_lock`.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_step.c`
- Purpose: maps PCI revision IDs or GMD-reported IP steps into normalized `enum intel_step` values for GT/media stepping comparisons.
- Important symbols: per-platform `intel_step_info` tables, `gmd_to_intel_step()`, `intel_step_init()`, and `intel_step_name()`.
- Dependencies/integration: relies on many platform-detection macros from `i915_drv.h` and fills `RUNTIME_INFO(i915)->step`; GMD path bypasses table lookup entirely.
- Risks/study notes: unknown revid handling is heuristic; it scans forward to the next populated entry and may be wrong when stepping order is non-monotonic. Header comment notes `gmd_to_intel_step()` assumes four numeric steps per letter.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_step.h`
- Purpose: small interface for step decoding and naming.
- Important symbols: `struct intel_step_info` with `graphics_step` and `media_step`, plus `intel_step_init()` and `intel_step_name()`.
- Dependencies/integration: pulls external step definitions from `<drm/intel/step.h>` and is consumed by runtime info initialization.
- Risks/study notes: the comment on four steps per letter is an ABI-like assumption for `gmd_to_intel_step()`; changes in enum layout would affect correctness.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_uncore.c`
- Purpose: central MMIO/forcewake implementation for i915 uncore access, including register read/write dispatch, forcewake domain setup, MMIO debug, suspend/resume handling, and register polling helpers.
- Important symbols/config: `intel_uncore_forcewake_get/put*()`, `intel_uncore_init_mmio()`, `intel_uncore_fw_domains_init()`, huge forcewake/shadow tables, `__intel_wait_for_register*()`, user forcewake wrappers, and selftest includes under `CONFIG_DRM_I915_SELFTEST`.
- Dependencies/integration: tightly couples runtime PM (`assert_rpm_wakelock_held`), GT/platform macros, IOSF/PMIC bus notifier flow, tracepoints (`trace_i915_reg_rw`), forcewake domain timers, and platform-specific MMIO/register maps.
- Risks: this file encodes hardware-specific forcewake coverage tables; wrong ranges or shadow tables can cause dead MMIO, unnecessary wakes, or missed wakeups. Timer-based delayed release and `wake_count` accounting are concurrency-sensitive. Suspend/resume paths deliberately unregister PMIC notifier and reset forcewake state.
- Study notes: read/write dispatch is selected at init time through `uncore->funcs`; pre-gen6, gen6/gen7, fw-table, vGPU, and media-GT paths differ substantially. `find_fw_domain()` plus `is_shadowed()` are core to understanding automatic forcewake behavior.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_uncore.h`
- Purpose: declares uncore state, forcewake domain enums, MMIO accessor APIs, and inline helpers used by the driver.
- Important symbols: `struct intel_uncore`, `enum forcewake_domain_id/domains`, `intel_uncore_funcs`, raw vs traced accessor macros, `intel_uncore_forcewake_for_reg()`, and wait/register RMW helpers.
- Dependencies/integration: depends on `intel_runtime_pm` assertions, MMIO register abstractions (`i915_reg_t`), and exposes both safe accessors and raw `*_fw` accessors for critical sections.
- Risks/study notes: 64-bit write access is intentionally unsupported and documented as dangerous. Raw accessors bypass tracing/locking/forcewake policy; callers must serialize and manage wake domains. `gsi_offset` is transparently applied by normal raw accessors but not by `raw_reg_read/write` macros.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_uncore_trace.c`
- Purpose: tracepoint definition unit for uncore MMIO trace events.
- Important symbols: `CREATE_TRACE_POINTS` and inclusion of `intel_uncore_trace.h`.
- Dependencies/integration: standard Linux tracepoint pattern; separated into a `.c` TU to instantiate the event metadata once.
- Risks/study notes: guarded by `#ifndef __CHECKER__`, so static analysis/checker builds skip tracepoint creation.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_uncore_trace.h`
- Purpose: defines the `i915_reg_rw` trace event for MMIO reads/writes.
- Important symbols: `TRACE_EVENT_CONDITION(i915_reg_rw, ...)`, fields `val/reg/write/len`, and `TRACE_INCLUDE_PATH/FILE`.
- Dependencies/integration: used by uncore accessors to record traced MMIO traffic only when the `trace` argument is true.
- Risks/study notes: event records only register offset, width, direction, and value halves; it does not capture forcewake domain context or caller identity.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_wakeref.c`
- Purpose: implements higher-level wakeref objects that acquire/release runtime PM around subsystem-specific `get/put` callbacks, including async/deferred release and autosuspend extension.
- Important symbols: `__intel_wakeref_get_first()`, `__intel_wakeref_put_last()`, delayed-work put path, `intel_wakeref_auto*()`, and `intel_ref_tracker_show()`.
- Dependencies/integration: builds on `intel_runtime_pm_get/put`, workqueues/timers, optional debug tracking, and is used by runtime-PM-adjacent subsystems such as LMEM userfault autosuspend delay.
- Risks/study notes: first-acquire and last-release paths run callbacks under `wf->mutex`; callback failure retains or unwinds runtime PM refs. Deferred put scheduling is used when sleeping/locking is unsafe. `intel_wakeref_auto()` only extends an already-active RPM state and uses refcount+timer choreography to merge extensions.

## `sources/bpf-next/drivers/gpu/drm/i915/intel_wakeref.h`
- Purpose: public wakeref API and data structures for refcounted subsystem wake management.
- Important symbols/config: `struct intel_wakeref`, `struct intel_wakeref_ops`, `intel_wakeref_get/put*()`, `intel_wakeref_lock/unlock`, debug tracking helpers, `INTEL_WAKEREF_DEF`, and `struct intel_wakeref_auto`.
- Dependencies/integration: depends on mutexes, delayed work, timers, ref trackers, and runtime PM; used by various i915 subcomponents to piggyback on device power state.
- Risks/study notes: `INTEL_WAKEREF_DEF` is an error-pointer sentinel and is normalized in tracker free paths. The API splits “ordinary put” from async/delayed put, so callers must pick a context-safe release path.

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp.c`
- Purpose: top-level PXP feature management: detect support mode, initialize controller GT/backend, manage lifecycle, readiness, session restart/teardown, and key/session validation.
- Important symbols: `intel_pxp_init()/fini()`, `intel_pxp_start()/end()`, `intel_pxp_get_readiness_status()`, `intel_pxp_key_check()`, `intel_pxp_invalidate()`, and KCR enable/disable helpers.
- Dependencies/integration: chooses between full PXP session support and tee-link-only support, depending on platform/GSC/MEI/HuC conditions; integrates with runtime PM, GSC-CS or TEE backend, VCS context creation, and context banning on invalidation.
- Risks: readiness semantics intentionally map to UAPI-like return values; callers need to distinguish not-ready vs unavailable. Invalidation races with execbuf are explicitly acknowledged. Backend selection depends on firmware/GSC/HuC availability and platform topology.
- Study notes: `arb_is_valid` is software truth for key validity, not just hardware session-in-play. `key_instance` is used to invalidate protected objects across session renewals.

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp.h`
- Purpose: public PXP API surface for init/lifecycle, readiness, termination, key validation, and invalidation.
- Important symbols: `intel_pxp_is_supported/enabled/active`, `intel_pxp_start/end`, `intel_pxp_get_readiness_status`, `intel_pxp_key_check`, `intel_pxp_invalidate`.
- Dependencies/integration: thin declaration layer consumed by PM, session, backend, and object/context code.
- Risks/study notes: interface exposes logical state (`enabled`, `active`) separately; many call sites need the stronger `enabled` or `active` check, not just “supported.”

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_cmd.c`
- Purpose: emits GPU command streams used to terminate a PXP session through a kernel-owned VCS context.
- Important symbols: `pxp_emit_session_selection()`, `pxp_emit_inline_termination()`, `pxp_request_commit()`, and `intel_pxp_terminate_session()`.
- Dependencies/integration: depends on request/ring helpers, GPU command opcodes (`MFX_WAIT`, `MI_FLUSH_DW`, `MI_SET_APPID`, `CRYPTO_KEY_EXCHANGE`), and the VCS context created in `intel_pxp.c`.
- Risks/study notes: session termination waits only `HZ/5`; timeout returns `-ETIME`. Breadcrumb init is optional per engine. Command buffer sizing is manual via `SESSION_TERMINATION_LEN(1) + WAIT_LEN`.

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_cmd.h`
- Purpose: declaration for session termination command submission.
- Important symbols: `intel_pxp_terminate_session(struct intel_pxp *pxp, u32 idx)`.
- Dependencies/integration: consumed by session teardown logic.
- Risks/study notes: no other command helpers are exported; command-stream construction remains private to the `.c` file.

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_cmd_interface_42.h`
- Purpose: defines firmware packet formats and command IDs for PXP API version 4.2 interactions used by the legacy TEE path.
- Important symbols: `PXP42_CMDID_INIT_SESSION`, `PXP42_CMDID_INVALIDATE_STREAM_KEY`, `pxp42_create_arb_in/out`, `pxp42_inv_stream_key_in/out`.
- Dependencies/integration: includes common header format from `intel_pxp_cmd_interface_cmn.h`; used by `intel_pxp_tee.c`.
- Risks/study notes: structs are `__packed`, so layout is protocol-sensitive. `protection_mode` and `session_id` are explicit wire fields, not host-only metadata.

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_cmd_interface_43.h`
- Purpose: defines firmware packet formats/limits for PXP API version 4.3, mainly GSC-backed flows including HuC auth and arb session creation.
- Important symbols: `PXP43_CMDID_START_HUC_AUTH`, `PXP43_CMDID_NEW_HUC_AUTH`, `PXP43_CMDID_INIT_SESSION`, `PXP43_MAX_HECI_INOUT_SIZE`, `pxp43_*` structs, and stream-id bit definitions.
- Dependencies/integration: used by `intel_pxp_gsccs.c` and `intel_pxp_huc.c`.
- Risks/study notes: packet size constants are critical to shared buffer sizing in GSCCS backend. Session creation uses encoded `header.stream_id` bits rather than separate session fields as in 4.2.

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_cmd_interface_cmn.h`
- Purpose: shared PXP firmware protocol definitions.
- Important symbols: `PXP_APIVER(x, y)`, `enum pxp_status`, and `struct pxp_cmd_header`.
- Dependencies/integration: included by both 4.2 and 4.3 packet definition headers; status codes are the subset handled in kernel logic.
- Risks/study notes: `header` uses a union for input `stream_id` vs output `status`; misuse across request/response directions would be easy. Bitfield macros define session-valid/app-type/session-id encoding.

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_debugfs.c`
- Purpose: exposes basic PXP state and a manual termination trigger in debugfs.
- Important symbols: `pxp_info_show()`, `pxp_terminate_set()`, and `intel_pxp_debugfs_register()`.
- Dependencies/integration: depends on debugfs, `intel_pxp_irq_handler()`, completion wait, and GT IRQ lock.
- Risks/study notes: `terminate_state` simulates a termination interrupt rather than directly calling teardown logic, so it exercises session work/IRQ flow. It only works when PXP is already active.

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_debugfs.h`
- Purpose: conditional declaration for PXP debugfs registration.
- Important symbols/config: `intel_pxp_debugfs_register()` real vs stub under `CONFIG_DRM_I915_PXP`.
- Dependencies/integration: keeps non-PXP builds link-clean.
- Risks/study notes: no runtime support check here; callers rely on `intel_pxp_is_supported()` in the implementation.

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_gsccs.c`
- Purpose: GSC-CS backend for PXP messaging, session creation/teardown, HuC/GSC readiness checks, and execution-resource management on platforms with a GSC engine.
- Important symbols: `gsccs_send_message*()`, `intel_pxp_gsccs_create_session()`, `intel_pxp_gsccs_end_arb_fw_session()`, `intel_pxp_gsccs_is_ready_for_sessions()`, and init/fini resource paths.
- Dependencies/integration: uses GSC HECI non-privileged submission, internal GEM objects/VMAs for packet and batch buffers, `tee_mutex` for serialized messaging, and runtime PM around HW init/fini.
- Risks: reply validity marker, pending-bit retry flow, and message handle reuse are protocol-critical. Resource init rewires `ce->vm` to the controller GT VM. Platform-config firmware errors set sticky `platform_cfg_is_bad`.
- Study notes: `host_session_handle` is a firmware correlation token, cleaned up with an empty-message call on teardown. Packet buffer is split into input and output halves at `PXP43_MAX_HECI_INOUT_SIZE`.

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_gsccs.h`
- Purpose: declarations/constants for the GSC-CS backend.
- Important symbols: retry limits (`GSC_PENDING_RETRY_MAXCOUNT`, `GSC_PENDING_RETRY_PAUSE_MS`) and computed `GSCFW_MAX_ROUND_TRIP_LATENCY_MS`.
- Dependencies/integration: used for timeout budgeting in PXP core and GSCCS backend.
- Risks/study notes: non-PXP stubs return false/0, so callers must still gate on backend availability or enabled state.

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_huc.c`
- Purpose: sends the PXP 4.3 HuC load/authenticate command through the TEE/GSC messaging path.
- Important symbols: `intel_pxp_huc_load_and_auth()`, `pxp43_start_huc_auth_in`, and acceptance of `PXP_STATUS_OP_NOT_PERMITTED` as a benign “already loaded” case.
- Dependencies/integration: depends on HuC firmware object DMA address, `intel_pxp_tee_stream_message()`, and PXP component presence.
- Risks/study notes: requires `pxp->pxp_component`; unlike GSCCS PXP session path, this uses the streaming-command interface. Output status validation is stricter than transport success.

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_huc.h`
- Purpose: declaration for HuC load/auth via PXP.
- Important symbols: `intel_pxp_huc_load_and_auth()`.
- Dependencies/integration: used by the TEE component bind path when HuC is loaded by GSC.
- Risks/study notes: small interface, but semantically tied to backend availability and firmware object setup.

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_irq.c`
- Purpose: handles PXP-related interrupts and KCR interrupt enable/disable lifecycle.
- Important symbols: `intel_pxp_irq_handler()`, `intel_pxp_irq_enable()/disable()`, `__pxp_set_interrupts()`, and `pxp_irq_reset()`.
- Dependencies/integration: uses GT reserved crypto interrupt registers, `gt->irq_lock`, runtime PM include only indirectly via other session work, and queues `session_work`.
- Risks/study notes: termination IRQ marks software state invalid immediately and defers the actual teardown/restart flow to worker context. Disable path assumes session is already inactive and flushes pending work after masking/resetting interrupts.

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_irq.h`
- Purpose: defines PXP interrupt bits and declares IRQ helpers.
- Important symbols: `GEN12_DISPLAY_*` interrupt bits and `GEN12_PXP_INTERRUPTS` aggregate.
- Dependencies/integration: shared by IRQ handling and debugfs termination simulation.
- Risks/study notes: stubs under `CONFIG_DRM_I915_PXP` off mean call sites can stay unconditional.

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_pm.c`
- Purpose: integrates PXP with system suspend, runtime suspend, and resume flows.
- Important symbols: `intel_pxp_suspend_prepare()`, `intel_pxp_suspend()`, `intel_pxp_resume_complete()`, `intel_pxp_runtime_suspend()`, `intel_pxp_runtime_resume()`, and `_pxp_resume()`.
- Dependencies/integration: coordinates `intel_pxp_end()`, invalidation, runtime PM wakerefs, and backend/component presence.
- Risks/study notes: non-GSC backend resumes only if component is bound again; GSC backend can reinit without component rebinding. Runtime suspend forcibly invalidates `arb_is_valid` and tears down HW state.

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_pm.h`
- Purpose: PM hook declarations with non-PXP stubs.
- Important symbols/config: suspend/runtime suspend/resume entry points gated by `CONFIG_DRM_I915_PXP`.
- Dependencies/integration: used from broader i915 PM orchestration.
- Risks/study notes: behavior is entirely compiled out for non-PXP builds.

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_regs.h`
- Purpose: defines KCR/PXP MMIO register offsets and bits.
- Important symbols: `GEN12_KCR_BASE`, `MTL_KCR_BASE`, `KCR_INIT()`, `KCR_SIP()`, `KCR_GLOBAL_TERMINATE()`, `KCR_INIT_ALLOW_DISPLAY_ME_WRITES`.
- Dependencies/integration: consumed by PXP core/session code to enable PXP, query session-in-play, and request global terminate.
- Risks/study notes: controller base differs between legacy and Meteor Lake/media-tile layouts; `intel_pxp.c` chooses which base to use.

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_session.c`
- Purpose: owns arb-session lifecycle, session-state polling, termination/restart workqueue logic, and event processing after IRQs or invalidations.
- Important symbols: `pxp_create_arb_session()`, `pxp_terminate_arb_session_and_global()`, `intel_pxp_terminate()`, `pxp_session_work()`, and `intel_pxp_session_management_init()`.
- Dependencies/integration: uses runtime PM around KCR MMIO, PXP command submission, GSCCS or TEE backend session commands, completion signaling, and context invalidation.
- Risks: `arb_is_valid` is cleared before teardown and restored only after successful recreation. Worker ignores events if runtime PM says device is suspended, leaving restart for later resume paths. Termination completion may arrive without request and is coalesced through event bits.
- Study notes: `ARB_SESSION` is fixed to the default protected-content session ID. `KCR_SIP` polling is used as hardware confirmation for both creation and teardown.

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_session.h`
- Purpose: declarations for PXP session-management setup and termination.
- Important symbols: `intel_pxp_session_management_init()` and `intel_pxp_terminate()`.
- Dependencies/integration: consumed by core, PM, IRQ, and backend code.
- Risks/study notes: stubs on non-PXP builds make higher-level code simpler but hide functionality entirely.

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_tee.c`
- Purpose: legacy/MEI-backed transport for PXP control and streaming messages, plus Linux component bind/unbind integration.
- Important symbols: `intel_pxp_tee_io_message()`, `intel_pxp_tee_stream_message()`, component bind/unbind ops, `alloc_streaming_command()`, `intel_pxp_tee_component_init/fini()`, and arb-session TEE commands.
- Dependencies/integration: depends on `i915_pxp_component` ops (`send/recv/gsc_command`), component framework, LMEM object allocation for dGPU streaming commands, runtime PM during bind, and optional HuC load via GSC after binding.
- Risks: component binding is asynchronous; many paths recheck `pxp_component` under `tee_mutex`. Stream-message path assumes single-page command buffers. Invalidation command retries up to three times because firmware/GT coherency is considered critical.
- Study notes: `device_link_add()` is used when `HAS_HECI_PXP(i915)` is false to enforce PM ordering. Full HW init on bind only happens if runtime PM indicates device is currently awake.

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_tee.h`
- Purpose: declarations for TEE transport init/fini and messaging helpers.
- Important symbols: component init/fini, arb-session create command, and `intel_pxp_tee_stream_message()`.
- Dependencies/integration: used by PXP core, session code, and HuC auth helper.
- Risks/study notes: unlike other PXP headers, this one includes `intel_pxp.h` directly, reflecting tighter coupling to the main state object.

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_types.h`
- Purpose: defines the full `struct intel_pxp` state layout shared across the PXP subsystem.
- Important symbols: backend resource block `gsccs_res`, controller GT pointer, component/link state, `arb_mutex`, `arb_is_valid`, `key_instance`, `stream_cmd`, IRQ/completion/work state, and session event bit definitions.
- Dependencies/integration: ties together core, backends, PM, IRQ, and session code; several fields are explicitly documented with locking or semantic contracts.
- Risks/study notes: `ctrl_gt` is the authoritative tile for KCR/GSC/VDBOX control and may differ from `to_gt(i915)` on media-tile systems. `session_events` are protected by `gt->irq_lock`, while tee messaging uses a separate mutex.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_active.c`
- Purpose: selftests for `i915_active` tracking, retirement callbacks, barriers, and diagnostic printing.
- Important symbols: `struct live_active`, `__live_active_setup()`, `live_active_wait()`, `live_active_retire()`, `live_active_barrier()`, `i915_active_live_selftests()`, and `i915_active_print()`.
- Dependencies/integration: uses kernel requests across UABI engines, software fences, `i915_active` core APIs, and `igt_flush_test()` to ensure retirement/idle behavior.
- Risks/study notes: tests intentionally hold submissions behind a heap fence to validate pre-submit accounting. `i915_active_print()` inspects internal tree/barrier state while holding an active reference.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_gem.c`
- Purpose: GEM live selftests covering suspend/hibernate-like flows and WW context object locking.
- Important symbols: `switch_to_context()`, `simulate_hibernate()`, `igt_pm_prepare/suspend/hibernate/resume()`, `igt_gem_suspend()`, `igt_gem_hibernate()`, and `igt_gem_ww_ctx()`.
- Dependencies/integration: exercises runtime PM, GGTT suspend/resume, GEM suspend/freeze paths, private PAT reinit on gen8+, mock file/context helpers, and object WW locking helpers.
- Risks/study notes: “hibernate” is simulated by manually trashing stolen memory after suspend/freeze because CI does not do full S4. Test correctness depends on being able to switch back into a live context after resume.

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/i915_gem_evict.c`
- Purpose: mock/live selftests for GGTT/VM eviction behavior, overcommit handling, cache-color-aware eviction, and request-context eviction pressure.
- Important symbols: `populate_ggtt()`, `igt_evict_something()`, `igt_overcommit()`, `igt_evict_for_vma()`, `igt_evict_for_cache_color()`, `igt_evict_vm()`, `igt_evict_contexts()`, and selftest entrypoints.
- Dependencies/integration: uses internal GEM object creation, GGTT pinning, eviction APIs, mock device support, runtime PM for live context test, and request/context creation on engines.
- Risks/study notes: “tiling quirk” is repurposed as ownership tagging in tests. `igt_evict_contexts()` fabricates a constrained GGTT by inserting unevictable nodes and checks that context GGTT allocations trigger eviction, which matters mainly on full-PPGTT systems.
