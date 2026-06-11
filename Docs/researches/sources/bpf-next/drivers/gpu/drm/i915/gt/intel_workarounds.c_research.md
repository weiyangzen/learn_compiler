# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_workarounds.c

Source group: `group-001680-e8692a03f053`
Grouped report: `Docs/researches/groups/group-001680-e8692a03f053_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_workarounds.c`
Purpose: central i915 GT/engine/context workaround registry and application engine. It builds sorted `i915_wa_list` tables, emits context-register programming into request rings, applies GT/engine MMIO workarounds directly, manages user MMIO whitelist programming, and provides verification/selftest hooks.

Important symbols/configuration:
- `wa_init_start()/wa_init_finish()` initialize and compact `i915_wa_list`; `WA_LIST_CHUNK` controls growth granularity.
- `_wa_add()` keeps workaround entries sorted by register offset and merges duplicate-register programming (`clr/set/read` accumulation).
- Helpers split MMIO styles: `wa_write_*`, `wa_masked_*`, and MCR-aware `wa_mcr_*`.
- Large platform dispatchers choose per-generation behavior: `*_ctx_workarounds_init()`, `*_gt_workarounds_init()`, whitelist builders, `rcs_engine_wa_init()`, `xcs_engine_wa_init()`, `general_render_compute_wa_init()`, `ccs_engine_wa_mode()`.
- Runtime entry points: `intel_engine_init_ctx_wa()`, `intel_engine_emit_ctx_wa()`, `intel_gt_init_workarounds()`, `intel_gt_apply_workarounds()`, `intel_engine_init_whitelist()`, `intel_engine_apply_whitelist()`, `intel_engine_init_workarounds()`, `intel_engine_verify_workarounds()`.
- Verification paths use `wa_verify()`, `wa_list_verify()`, and `engine_wa_list_verify()`; some entries deliberately skip readback by setting `read = 0`.

Dependencies:
- Deeply tied to i915 register definitions and platform macros from `i915_reg.h`, `intel_gt_regs.h`, `intel_gpu_commands.h`, `intel_gt_mcr.h`, `intel_ring.h`, `intel_gt_ccs_mode.h`.
- Uses uncore/forcewake and MCR steering APIs (`intel_uncore_*`, `intel_gt_mcr_*`), request/ring emission, engine PM pinning, scratch VMA creation, and selftest inclusion.
- Depends on engine/GT topology (`for_each_engine`, `gt->type`, engine class/flags, IP/step macros).

Integration role:
- Sits between platform identification and hardware programming. Context WAs are baked into default contexts via `MI_LOAD_REGISTER_IMM`; engine/GT WAs are replayed after reset/suspend/resume; whitelist entries configure `RING_FORCE_TO_NONPRIV`; GuC/execlists verification paths consume the same lists.
- Also carries non-official “fake workarounds” and performance tuning so they share ordering, conflict resolution, and validation machinery.

Risks:
- Very high platform-branch complexity; behavior changes by graphics IP, stepping, engine class, and GT type. Regression risk is dominated by wrong guard conditions or overlapping duplicate register programming.
- `_wa_add()` merges same-register workarounds; that is convenient but can mask conflicting intent if `clr/set` semantics are misunderstood.
- Several workarounds intentionally disable readback verification for write-only or firmware-locked registers; correctness then relies on comments/spec knowledge rather than runtime proof.
- `wa_list_srm()` skips MCR-ranged registers for ring-based verification because CS MMIO routing cannot be trusted there, so verification coverage is partial by design.

Study notes:
- The top-of-file documentation is the best map: context vs engine vs GT vs whitelist vs batchbuffer workaround classes.
- The dispatch functions (`__intel_engine_init_ctx_wa`, `gt_init_workarounds`, `intel_engine_init_whitelist`, `engine_init_workarounds`) show how the same WA framework is reused for different reset/persistence domains.
- `mcr_range()` and `xehp_init_mcr()/icl_wa_init_mcr()` are key if studying multi-cast register steering on newer platforms.
