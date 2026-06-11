# Research: sources/bpf-next/net/atm/proc.c

Source group: `group-004026-e3c2ab4e1bfe`
Grouped report: `Docs/researches/groups/group-004026-e3c2ab4e1bfe_research.md`

## `sources/bpf-next/net/atm/proc.c`
- Purpose: `/proc/net/atm` implementation for devices, PVCs, SVCs, and generic VCC visibility.
- Important symbols: seq iterators for devices and VCC hash walks; formatters `atm_dev_info()`, `pvc_info()`, `vcc_info()`, `svc_info()`; `atm_proc_dev_register()` exposes per-device `proc_read`.
- Dependencies: consumes `atm_devs` list and `vcc_hash`/`vcc_sklist_lock`; optional per-device `ops->proc_read`; bound to `init_net`.
- Integration role: user-observable diagnostics surface for ATM core/device state; device registration hooks in `resources.c`.
- Risks: VCC iteration holds `vcc_sklist_lock` in read mode across seq operations; printed data comes directly from live objects and can race with teardown if invariants break elsewhere; proc interfaces are global to `init_net`.
- Study notes: `/proc/net/atm/{devices,pvc,svc,vc}` are generated here. `pde_data()` selects family filtering for PVC vs SVC seq views.
