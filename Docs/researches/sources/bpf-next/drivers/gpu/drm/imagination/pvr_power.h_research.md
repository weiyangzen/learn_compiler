# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_power.h

Source group: `group-001698-a0a011bfa226`
Grouped report: `Docs/researches/groups/group-001698-a0a011bfa226_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_power.h`
Purpose: public power-management header exposing watchdog/reset/runtime-PM helpers and platform power-sequence ops.

Important symbols/configuration:
- `pvr_watchdog_init/fini()`, `pvr_device_lost()`, `pvr_power_is_idle()`, suspend/resume/idle callbacks, `pvr_power_reset()`.
- Inline runtime-PM wrappers `pvr_power_get()` and `pvr_power_put()`.
- `struct pvr_power_sequence_ops` defines the platform contract: `init`, `power_on`, `power_off`.
- Externs expose the two implementations: `pvr_power_sequence_ops_manual` and `_pwrseq`.

Dependencies:
- Pulls in `pvr_device.h` and runtime PM headers; consumers are expected to already have `struct pvr_device`.

Integration role:
- Central header for every subsystem that needs safe power references or reset entry points.
- The inline PM wrappers are the lightweight path; `pvr_power_reset()` is the heavy recovery path.

Risks:
- `pvr_power_get()` is a thin `pm_runtime_resume_and_get()` wrapper; callers must handle errors and device-lost cases themselves.
- The sequence-op abstraction is minimal, so platform-specific implementations must also satisfy timing/order requirements not expressed in the type.

Study notes:
- The public surface is intentionally small; most sequencing detail stays in `pvr_power.c`.
- This header is the handoff point between generic driver code and board/platform power integration.
