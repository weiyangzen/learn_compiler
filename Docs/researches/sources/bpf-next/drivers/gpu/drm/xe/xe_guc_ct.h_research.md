# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_ct.h

Source group: `group-001836-9112b0721518`
Grouped report: `Docs/researches/groups/group-001836-9112b0721518_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_ct.h`
- Public CT API exposing init/start/stop/runtime hooks, send/send-recv variants, snapshot/print helpers, and lightweight state predicates.
- Key helpers are `xe_guc_ct_initialized()`, `xe_guc_ct_enabled()`, `xe_guc_ct_irq_handler()`, and convenience wrappers like `xe_guc_ct_send_block()`.
- Study note: this header cleanly separates normal send paths, G2H-handler-safe send, and “no fail during reset” send semantics.
