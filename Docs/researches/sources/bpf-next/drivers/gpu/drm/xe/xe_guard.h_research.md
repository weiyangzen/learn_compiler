# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guard.h

Source group: `group-001836-9112b0721518`
Grouped report: `Docs/researches/groups/group-001836-9112b0721518_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guard.h`
- Defines `struct xe_guard`, a small semaphore-like guard for mutually excluding “exclusive” use from “lockdown” mode rather than protecting arbitrary data.
- Key behavior is encoded in `counter`: `0` idle, `<0` exclusive active, `>0` lockdown nesting count. `xe_guard_arm()` returns `-EBUSY`, `-EPERM`, or `-EUSERS` depending on the conflicting state; `xe_guard_disarm()` validates matching release mode.
- Visible risk: this header uses `guard(spinlock)` scope locking but only includes `<linux/spinlock.h>`, so it relies on external macro/type availability; it also tracks only the last `owner`, so debug provenance is intentionally lossy under repeated lockdowns.
