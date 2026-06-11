## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_types.h`
- Purpose: central type/constant header for i915 GT engines; it defines engine classes/IDs, execlists state containers, stats structs, TLB invalidation metadata, and the main `struct intel_engine_cs`.
- Important symbols/configuration: engine class macros (`RENDER_CLASS`..`COMPUTE_CLASS`), engine count limits (`I915_MAX_VCS`, `I915_MAX_BCS`, etc.), `enum intel_engine_id`, `intel_engine_mask_t`, `VIRTUAL_ENGINES`, `DECLARE_EWMA(_engine_latency, 6, 4)`, and engine capability flags such as `I915_ENGINE_HAS_PREEMPTION`, `I915_ENGINE_HAS_TIMESLICES`, `I915_ENGINE_IS_VIRTUAL`.
- `struct intel_engine_execlists` is the key submission-state record: timers for timeslice/preempt, `active`/`inflight`/`pending` request arrays, CSB pointers, virtual-engine RB tree, and selftest hooks. `struct intel_engine_cs` then embeds this plus PMU, status page, workarounds, IRQ hooks, reset hooks, submission callbacks, stats, tunables, and OA group mapping.
- Dependencies: Linux core containers/timers/seqcount/rbtree/irq_work, plus i915-local scheduler, PMU, context, timeline, uncore, wakeref, and workaround types.
- Integration role: this is the ABI between engine-management code and backends such as execlists or GuC; most engine code will fill function pointers and flags here, then consume the inline helpers like `intel_engine_has_preemption()`.
- Risks: this struct is concurrency-heavy and stateful; mis-setting flags or callbacks can silently desynchronize reset, power, IRQ, or submission behavior. The union for UABI registration (`uabi_llist`/`uabi_list`/`uabi_node`) is particularly easy to misuse across lifecycle phases.
- Study notes: track `intel_engine_cs` field groups in order: identity/UABI, scheduling/context state, power/legacy state, callbacks, execlists, flags/parser tables, stats/props. The inline flag helpers are the intended read path for most features.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_user.c`
- Purpose: builds and exposes the user-visible engine map (UABI class/instance namespace), including stable naming, RB-tree lookup, legacy execbuf index mapping, and scheduler capability reporting.
- Important symbols/configuration: `intel_engine_lookup_user()` searches `i915->uabi_engines`; `intel_engine_add_user()` appends engines into a lockless llist during discovery; `uabi_classes[]` maps internal classes to `I915_ENGINE_CLASS_*`; `intel_engine_class_repr()` provides short names like `rcs`, `bcs`, `vcs`.
- `intel_engines_driver_register()` is the main registration pass: it drains/sorts pending engines, skips unrecoverable GTs, assigns `uabi_class`/`uabi_instance`, renames `engine->name`, inserts engines into the RB tree, sets `legacy_idx`, runs debug self-checks, then computes `i915->caps.scheduler`.
- Dependencies: engine flag bits from `intel_engine_types.h`, engine scheduler objects, GuC submission detection, RB/list/llist helpers, and `for_each_uabi_engine`.
- Integration role: this is the bridge between internal engine topology and the DRM userspace-facing engine enumeration used by query IOCTLs and scheduling capability exposure.
- Risks: ordering assumptions matter. The RB insertion logic assumes sorted manifest order after `list_sort()`, and `set_scheduler_caps()` assumes “all engines must agree” semantics, so mixed engine capabilities collapse to the intersection.
- Study notes: read the flow as `intel_engine_add_user()` during engine init, then `intel_engines_driver_register()` once enumeration is complete. The selftest block is valuable because it documents intended invariants for class/instance numbering and context-isolation consistency.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_engine_user.h`
- Purpose: small public interface for the user-engine registration/lookup layer.
- Important symbols/configuration: declarations for `intel_engine_lookup_user()`, `intel_engines_has_context_isolation()`, `intel_engine_add_user()`, `intel_engines_driver_register()`, and `intel_engine_class_repr()`.
- Dependencies: only forward declarations for `drm_i915_private` and `intel_engine_cs`, plus `u8` from `<linux/types.h>`.
- Integration role: lets other GT/driver code register engines during init, finalize UABI exposure, and perform user-class lookups without depending on the `.c` internals.
- Risks: none in the header itself; the main constraint is callers must respect the registration lifecycle implied by the implementation.
- Study notes: this header marks the minimal API surface for engine-to-userspace naming and lookup.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_execlists_submission.c`
- Purpose: full execlists backend for logical-ring submission on Gen8+; it handles queueing, ELSP submission, CSB processing, timeslicing, preemption, reset interaction, virtual engines, context pinning, and debug dumping.
- Important symbols/configuration: CSB status bits/macros (`GEN8_CTX_STATUS_*`, `GEN12_*`, `XEHP_*`), `EXECLISTS_REQUEST_SIZE`, `struct virtual_engine`, and the core state transitions through `execlists_dequeue()`, `process_csb()`, `execlists_submission_tasklet()`, `execlists_irq_handler()`, and `intel_execlists_submission_setup()`.
- Submission flow: requests enter via `execlists_submit_request()`, are organized in scheduler priolists/RB trees, optionally merged by context, written to ELSP by `execlists_submit_ports()`, promoted from `pending` to `inflight` in `process_csb()`, then retired via `execlists_schedule_out()`. Preemption/timeslice decisions are made by `need_preempt()`, `timeslice_expired()`, and `start_timeslice()`.
- Virtual engine flow: `execlists_create_virtual()` builds a synthetic engine/context over sibling physical engines; `virtual_submit_request()` stores one pending request; `virtual_submission_tasklet()` inserts per-sibling RB nodes by priority; physical-engine dequeue then steals that request through `first_virtual_engine()`.
- Reset/error handling: `execlists_capture()` freezes the guilty request for coredump capture, `execlists_reset_*` drains CSB and rewinds/cancels queues, `execlists_reset_prepare()` disables the tasklet and stops CS, and timeout/error bits (`ERROR_CSB`, `ERROR_PREEMPT`) escalate into `execlists_reset()`.
- Dependencies: this file is deeply tied to `intel_context`, `i915_request`, `i915_sched_engine`, breadcrumbs, LRC helpers, PM/forcewake, engine IRQ registers, and architecture-specific emit helpers (`gen8_emit_*`, `gen12_emit_*`, `xehp_emit_*`).
- Integration role: this is the concrete implementation behind `engine->submit_request`, `engine->cops`, reset hooks, IRQ hooks, and busyness accounting when an engine runs in execlists mode rather than GuC submission.
- Risks: extremely concurrency-sensitive. Correctness depends on lock ordering, RCU, timer/tasklet interplay, memory barriers (`wmb`, `rmb`, `smp_wmb`), and exact HW event interpretation. Many comments mark hardware workarounds and “magic” sequences; changing them casually risks hangs, lost tracking, or replay corruption.
- Study notes: read in this order: setup (`intel_execlists_submission_setup`), enqueue/dequeue (`execlists_submit_request`, `execlists_dequeue`), CSB consumption (`process_csb`), reset paths, then virtual-engine support. The most important conceptual split is between software queue state (`sched_engine`) and hardware-tracked state (`pending`/`inflight`/`active`).

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_execlists_submission.h`
- Purpose: public declarations for the execlists backend plus context-status notifier enum values.
- Important symbols/configuration: `INTEL_CONTEXT_SCHEDULE_IN`, `INTEL_CONTEXT_SCHEDULE_OUT`, `INTEL_CONTEXT_SCHEDULE_PREEMPTED`, setup entrypoint `intel_execlists_submission_setup()`, debug dump helpers, and `intel_engine_in_execlists_submission_mode()`.
- Dependencies: forward declarations only for printer, request, context, engine, and GT types.
- Integration role: used by engine init and debug/reporting code to bind or introspect the execlists backend.
- Risks: the enum values are notifier API surface; consumers must treat them as state labels, not as exhaustive context lifecycle.
- Study notes: this header is intentionally narrow; nearly all behavior lives in the `.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_ggtt.c`
- Purpose: implementation of GGTT probing, initialization, suspend/resume, PTE encode/decode, VMA bind/unbind, platform-specific invalidate paths, optional bind-context-based GGTT updates, aliasing PPGTT setup, and resource reservation.
- Important symbols/configuration: `i915_ggtt_init_hw()`, `i915_ggtt_suspend_vm()`, `i915_ggtt_resume_vm()`, `intel_ggtt_bind_vma()`, `intel_ggtt_unbind_vma()`, per-gen PTE helpers (`gen8_ggtt_pte_encode`, `mtl_ggtt_pte_encode`, `gen6_*`), and probe/setup functions (`gen8_gmch_probe`, `gen6_gmch_probe`, `ggtt_probe_hw`, `init_ggtt`).
- Key behaviors: newer platforms optionally update GGTT via a BCS0 bind context (`gen8_ggtt_bind_ptes`) when `intel_gt_is_bind_context_ready()`, otherwise they fall back to CPU/MMIO writes. Invalidate behavior varies between plain GGTT flushes and GuC-assisted TLB invalidation (`guc_ggtt_invalidate`).
- Address-space management: reserves error-capture space and a top GGTT region for GuC firmware, clears holes to scratch, enforces a final guard page, supports aliasing PPGTT on `INTEL_PPGTT_ALIASING`, and rewires bind/unbind ops accordingly.
- Dependencies: DRM MM and GEM VMA/object infrastructure, GT PM/engine context/request machinery, scatterlist iterators, runtime PM, Intel uncore MMIO, GuC/uc interfaces, and multiple platform feature macros.
- Integration role: this file is the core GGTT VM implementation used by GEM/GT code for global mappings, BAR aperture visibility, firmware placement, suspend/resume restoration, and some error-capture/reset paths.
- Risks: platform branching is dense and correctness depends on choosing the right PTE format, invalidate path, and mapping method. Binder-based updates add request/PM dependencies to what is otherwise a page-table write path; failures intentionally fall back, so behavior can vary at runtime.
- Study notes: separate the file mentally into four areas: init/probe, PTE update primitives, suspend/resume, and aliasing/bind-context extras. The bind path is worth tracing because it crosses memory-management and engine-submission layers.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_ggtt_fencing.c`
- Purpose: manages legacy GGTT fence registers used for tiled detiling semantics, including fence programming, allocation/stealing, revoke/restore, and swizzling detection/fixup.
- Important symbols/configuration: per-gen fence writers (`i830_write_fence_reg`, `i915_write_fence_reg`, `i965_write_fence_reg`), `fence_update()`, `__i915_vma_pin_fence()`, `i915_reserve_fence()`, `intel_ggtt_restore_fences()`, and swizzling helpers (`detect_bit_6_swizzle`, `i915_gem_object_do_bit_17_swizzle`, `i915_gem_object_save_bit_17_swizzle`).
- Fence management: fences live on `ggtt->fence_list`, can be pinned, stolen, or reserved for vGPU, and are lazily reprogrammed. `fence_update()` also synchronizes with GPU/CPU access by waiting active users, revoking mmaps, and optionally skipping HW writes when runtime suspended.
- Swizzling: the file detects platform/channel-dependent bit-6 swizzle mode from chipset registers, sets driver quirks when unknown, and provides per-page bit-17 save/restore logic by physically swapping 64-byte chunks.
- Dependencies: GGTT VM/VMA/object structures, runtime PM and uncore access, display pending flip tracking, vGPU availability registers, and platform memory-controller registers.
- Integration role: older tiled-display/render paths still depend on these fence registers; the swizzle state also feeds GEM tiling behavior and object pinning policy.
- Risks: fence state touches CPU mappings, GPU activity, and runtime suspend simultaneously. The swizzle code deliberately lies to userspace when hardware state is uncertain and compensates with `GEM_QUIRK_PIN_SWIZZLED_PAGES`, so behavior under odd memory topologies is defensive rather than exact.
- Study notes: the two main threads are independent: fence register lifecycle and tiling swizzle handling. For fence allocation behavior, follow `fence_find()` plus `__i915_vma_pin_fence()`.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_ggtt_fencing.h`
- Purpose: declarations and data structure for GGTT fence-register handling.
- Important symbols/configuration: `struct i915_fence_reg` with LRU link, `vma`, `pin_count`, `active`, dirty/tiling parameters, plus APIs to reserve/unreserve fences, restore fence state, and save/apply bit-17 swizzling.
- Dependencies: list support, `i915_active`, forward declarations for GGTT/VMA/GT/GEM object/SG table.
- Integration role: shared contract between GGTT fencing implementation and callers needing fence pinning or swizzle maintenance.
- Risks: callers must respect VM mutex and runtime PM requirements enforced in the `.c`; the header itself just exposes the state shape.
- Study notes: `dirty` is important conceptually: it tracks when software’s notion of a fence no longer matches programmed hardware.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_ggtt_gmch.c`
- Purpose: GGTT backend for pre-gen6 / GMCH-style platforms using the `intel-gtt` AGP/GMCH helpers instead of direct GTTMMADR programming.
- Important symbols/configuration: `gmch_ggtt_insert_page()`, `gmch_ggtt_insert_entries()`, `gmch_ggtt_clear_range()`, `gmch_ggtt_invalidate()`, `intel_ggtt_gmch_probe()`, and `intel_ggtt_gmch_enable_hw()`.
- Platform behavior: maps PAT choice onto AGP flags (`AGP_USER_MEMORY` vs `AGP_USER_CACHED_MEMORY`), and optionally enables `ggtt->do_idle_maps` for Gen5 mobile + VT-d via `needs_idle_maps()`.
- Dependencies: `intel_gmch_*` helpers from `intel-gtt`, GT/GGTT core types, PCI/device info, and VT-d detection.
- Integration role: selected by `ggtt_probe_hw()` for older platforms; it plugs the same `i915_address_space` method table used by newer direct-MMIO GGTT backends.
- Risks: the VT-d quirk is performance-impacting and indicates correctness depends on draining DMA before unmaps on affected systems.
- Study notes: this file is intentionally small because most heavy lifting is delegated to the shared `intel-gtt` layer.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_ggtt_gmch.h`
- Purpose: declaration layer for the GMCH GGTT backend, with x86-only real APIs and non-x86 stubs.
- Important symbols/configuration: `intel_ggtt_gmch_flush()`, `intel_ggtt_gmch_enable_hw()`, `intel_ggtt_gmch_probe()`, and stubbed `-ENODEV` inline fallbacks under `!CONFIG_X86`.
- Dependencies: `intel_gtt.h` for core GGTT types and error codes.
- Integration role: lets common GGTT code compile across architectures while only exposing the legacy GMCH implementation on x86.
- Risks: callers must handle `-ENODEV` on non-x86 builds.
- Study notes: this is a platform-guard header, not a policy layer.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gpu_commands.h`
- Purpose: shared command encoding header for Intel GPU instructions, especially MI/3D/media/GSC commands and bitfield helpers used by emitters and command parser logic.
- Important symbols/configuration: alignment constants, generic instruction-field macros (`INSTR_CLIENT_SHIFT`, `MI_INSTR`, `GFX_INSTR`, `MEDIA_INSTR`, `GSC_INSTR`), a very large set of concrete command encodings (`MI_BATCH_BUFFER_START`, `MI_LOAD_REGISTER_IMM`, `PIPE_CONTROL_*`, `MI_UPDATE_GTT`, `GSC_FW_LOAD`, etc.), and helpers like `gen8_canonical_addr()` and `__gen6_emit_bb_start()`.
- Dependencies: only `<linux/bitops.h>` plus kernel bitfield macros already in scope from other includes.
- Integration role: this is low-level ABI/binary-tooling material. Engine emit code relies on these exact encodings when building ring commands, and parser code uses opcode/length helpers such as `MI_OPCODE`, `IS_MI_LRI_CMD`, and `MI_LRI_LEN`.
- Risks: this header encodes hardware packet formats directly; wrong bits mean GPU faults or silent corruption. Several macros are generation-specific or overloaded by platform, so callers must gate usage carefully.
- Study notes: best read by command family: MI, 3D/BLT, media, parser-only commands, then address helpers. It is a reference table more than executable logic.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gsc.c`
- Purpose: initializes and tears down GSC/HECI auxiliary devices, optional GSC LMEM backing, IRQ descriptors, and GT-side IRQ dispatch for the Graphics Security Controller.
- Important symbols/configuration: `struct gsc_def` tables for DG1 and DG2, `gsc_init_one()`/`gsc_destroy_one()`, `gsc_ext_om_alloc()` for extended operational memory, `gsc_irq_init()`, and `intel_gsc_irq_handler()` which maps GT interrupt bits to per-interface IRQ handling.
- Platform behavior: only tile 0 is initialized; HECI1 is skipped if `!HAS_HECI_PXP`; DG2 HECI1 gets a 4 MiB LMEM buffer; some interfaces can opt into polling via `use_polling`.
- Dependencies: Linux IRQ and auxiliary-device framework, MEI aux-device interface, GEM LMEM object allocation/pinning, GT/HuC notifier hooks, and platform macros like `IS_DG1`, `IS_DG2`, `HAS_HECI_GSC`.
- Integration role: exposes GSC endpoints to the MEI subsystem by creating auxiliary devices backed by PCI BAR subranges and optional LMEM, while the GT interrupt path forwards HECI interface interrupts into generic IRQ handling.
- Risks: resource lifetime is nontrivial. IRQ descs, auxiliary devices, LMEM objects, and HuC notifier registration must unwind in the right order; the code centralizes cleanup in `gsc_destroy_one()` to manage that.
- Study notes: follow one interface at a time. `gsc_init_one()` is the full construction path, and `intel_gsc_irq_handler()` is the only runtime hot path shown here.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gsc.h`
- Purpose: public type and API definition for GSC state owned by an `intel_gt`.
- Important symbols/configuration: `INTEL_GSC_NUM_INTERFACES`, `GSC_IRQ_INTF(_x)` bit mapping, `struct intel_gsc` and nested `intel_gsc_intf` fields (`adev`, `gem_obj`, `irq`, `id`), plus init/fini/IRQ-handler declarations.
- Dependencies: basic types and forward declarations for `drm_i915_private`, `intel_gt`, and `mei_aux_device`.
- Integration role: gives GT code a compact embedded state container for two GSC interfaces and the external lifecycle functions used by init/teardown/IRQ code.
- Risks: `GSC_IRQ_INTF` uses descending bits 15 and 14 by design; interrupt code must match that exact encoding.
- Study notes: the header documents ownership well: each interface may have an aux device, optional GEM object, and an IRQ, with `-1` meaning no IRQ.
