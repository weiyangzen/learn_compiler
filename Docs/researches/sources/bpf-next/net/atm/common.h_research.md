# Research: sources/bpf-next/net/atm/common.h

Source group: `group-004026-e3c2ab4e1bfe`
Grouped report: `Docs/researches/groups/group-004026-e3c2ab4e1bfe_research.md`

## `sources/bpf-next/net/atm/common.h`
- Purpose: shared ATM socket API surface for the `net/atm` subtree.
- Important symbols: declares common VCC operations, PVC/SVC/sysfs/proc init hooks, `svc_change_qos()`, and `atm_dev_release_vccs()`.
- Dependencies: conditional `atm_proc_*()` stubs behind `CONFIG_PROC_FS`; uses kernel socket and poll types.
- Integration role: thin contract layer between `common.c`, `pvc.c`, `svc.c`, `proc.c`, and callers needing cross-file ATM helpers.
- Risks: header exposes functions with strong state/locking expectations but does not document them; callers must know when socket locking is required.
- Study notes: useful map of subsystem boundaries: common socket ops, family init/exit, proc/sysfs, and SVC-specific QoS hook.
