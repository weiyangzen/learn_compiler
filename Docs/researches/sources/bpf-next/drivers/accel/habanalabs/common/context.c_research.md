# Research: sources/bpf-next/drivers/accel/habanalabs/common/context.c

Source group: `group-000978-7e6e0c1e1403`
Grouped report: `Docs/researches/groups/group-000978-7e6e0c1e1403_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/context.c`
- Purpose: owns `hl_ctx` lifecycle, per-context fence storage, and encapsulated-signal handle management.
- Important symbols/configuration:
  - `encaps_handle_do_release()` and its three wrappers define whether release also drops the reserved SOB and/or the context reference.
  - `hl_ctx_init()` sets up refcounting, `cs_pending`, outcome-store freelists/hash, ASID/VM state, CB VA pool, encapsulated-signal manager, and timestamp-registration mutex.
  - `hl_ctx_fini()` tears down pending fences, VM/ASID/debug state, decoder state, and encapsulated-signal leftovers.
  - `hl_ctx_get_fence_locked()`, `hl_ctx_get_fence()`, `hl_ctx_get_fences()` implement sequence-to-fence lookup over the `cs_pending` ring.
  - `hl_get_compute_ctx()` returns the single active user compute context, taking a safe ref if it still exists.
- Dependencies:
  - Depends on device callbacks `asic_funcs->ctx_init/ctx_fini`.
  - Uses VM/MMU/CB/ASID helpers, decoder teardown, hardware-block memory tracking, IDR, hash/list primitives, and fence helpers from the CS layer.
- Integration role:
  - `command_submission.c` stores every in-flight fence in `ctx->cs_pending` and consults it for waits.
  - Device reset/debugfs paths use `hl_get_compute_ctx()` to inspect or coordinate with the current compute context.
  - Encapsulated signal reservations survive long enough to be consumed by later wait/unreserve operations through `ctx->sig_mgr`.
- Risks:
  - The code assumes a single active compute context per device/process path; comments explicitly note this is a temporary restriction.
  - Fence lookup semantics depend on the ring window: too-new sequences return `-EINVAL`, too-old recycled ones return `NULL`, which higher layers must interpret correctly.
  - `hl_encaps_sig_mgr_fini()` expects rollback to have cleaned the IDR already; non-empty cleanup is treated as abnormal.
- Study notes:
  - Treat `cs_pending` plus `outcome_store` as the full wait-history model: live fences in the ring, recent completed results in the bounded outcome cache.
  - The three encapsulated-signal release wrappers matter because different call sites own different pieces of the handle lifecycle.
