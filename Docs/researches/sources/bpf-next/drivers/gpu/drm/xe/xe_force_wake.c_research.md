# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_force_wake.c

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_force_wake.c`
Purpose: manages GT forcewake domains: initialization, domain refcounting, MMIO wake/sleep requests, ack polling, and stringification. Important symbols: `xe_force_wake_init_gt()`, `xe_force_wake_init_engines()`, `xe_force_wake_get()`, `xe_force_wake_put()`, `xe_force_wake_domain_to_str()`. Dependencies/integration: uses GT MMIO register definitions, SR-IOV VF bypass behavior, per-domain masks/acks, and GT logging/assert helpers; widely used around register access paths needing powered domains. Risks/study notes: `XE_FORCEWAKE_ALL` is a special pseudo-domain bit outside the real domain mask; get/put only manipulate initialized domains; VF mode short-circuits control/ack operations entirely, so callers rely on virtualization guarantees.
