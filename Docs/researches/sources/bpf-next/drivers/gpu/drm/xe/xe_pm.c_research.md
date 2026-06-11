# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pm.c

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pm.c`
- Purpose: main system suspend/resume and runtime PM implementation, including D3cold policy and lockdep instrumentation.
- Important symbols: `xe_pm_suspend()/resume()`, `xe_pm_runtime_suspend()/resume()`, `xe_pm_runtime_get/put*()`, `xe_pm_d3cold_allowed_toggle()`, PM notifier callback, lockdep maps, `xe_pm_init*_...()`.
- Dependencies/integration: coordinates display, GT suspend paths, BO eviction/restore, IRQ, I2C, PXP, PCODE readiness, late-bind firmware, SR-IOV VF CCS, TTM VRAM usage, runtime PM core, and DMI quirking.
- Risks/study notes: this file is heavily concurrency-sensitive. It uses dummy lockdep maps to model deadlock-prone resume paths, tracks callback task to avoid recursive PM assertions, and distinguishes D3hot vs D3cold resume flows. Incorrect outer wakeref usage triggers warnings rather than hard failure.
