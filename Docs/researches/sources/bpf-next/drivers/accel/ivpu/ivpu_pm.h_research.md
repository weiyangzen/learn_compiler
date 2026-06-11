# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_pm.h

Source group: `group-001014-f382bbd3799d`
Grouped report: `Docs/researches/groups/group-001014-f382bbd3799d_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_pm.h`
- Purpose: declares PM state container and exported PM/recovery/runtime helpers.
- Important symbols: `struct ivpu_pm_info` stores recovery and timeout work items, reset rwsem, reset/engine-reset counters, and DCT percentage.
- Dependencies: uses Linux workqueue and rwsem types; ties into PCI and generic device callbacks.
- Integration role: small public surface used by probe/remove, job submission, and IRQ/recovery code.
- Risks: external callers must honor `__must_check` on `ivpu_rpm_get()`.
- Study notes: header layout mirrors major PM subsystems: init/enable/disable, callbacks, reset, runtime refs, recovery, and DCT.
