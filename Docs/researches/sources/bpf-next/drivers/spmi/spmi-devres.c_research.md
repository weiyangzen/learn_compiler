# Research: sources/bpf-next/drivers/spmi/spmi-devres.c

Source group: `group-003313-409b9dba6478`
Grouped report: `Docs/researches/groups/group-003313-409b9dba6478_research.md`

## `sources/bpf-next/drivers/spmi/spmi-devres.c`
Purpose: devres wrappers for SPMI controller allocation and registration.

Important symbols/configuration:
- `devm_spmi_controller_alloc()` wraps `spmi_controller_alloc()` and arranges `spmi_controller_put()` on release.
- `devm_spmi_controller_add()` wraps `spmi_controller_add()` and arranges `spmi_controller_remove()` on release.

Dependencies:
- Device resource management (`devres_alloc`, `devres_add`) and SPMI core allocation/add/remove APIs.

Integration role:
- Shared helper layer used by controller drivers such as the HiSilicon and Apple backends to reduce manual cleanup code.

Risks:
- Very small surface; the main requirement is understanding the lifecycle difference between `*_alloc` and `*_add` helpers so drivers do not double-remove or leak references.

Study notes:
- This file documents the expected SPMI controller ownership model more clearly than comments elsewhere: allocation and bus registration are distinct devres-managed steps.
