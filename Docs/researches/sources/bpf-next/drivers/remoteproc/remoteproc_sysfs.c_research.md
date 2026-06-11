# Research: sources/bpf-next/drivers/remoteproc/remoteproc_sysfs.c

Source group: `group-003137-195cb0233001`
Grouped report: `Docs/researches/groups/group-003137-195cb0233001_research.md`

## `sources/bpf-next/drivers/remoteproc/remoteproc_sysfs.c`
- Provides the user-facing sysfs control plane for each remoteproc device class instance.
- Important symbols: RW attributes `recovery`, `coredump`, `firmware`, `state`; RO attribute `name`; `rproc_is_visible()` can force the mutating attributes read-only via `rproc->sysfs_read_only`.
- Dependencies: device class support (`rproc_class`), remoteproc core entry points (`rproc_boot`, `rproc_shutdown`, `rproc_detach`, `rproc_set_firmware`, `rproc_trigger_recovery`), and public state/dump enums.
- Integration role: exported as the device class from `remoteproc_core.c`; this is the stable admin interface for start/stop/detach and runtime policy changes.
- Risks: `firmware_show()` exposes `"unknown"` for externally started attached processors, reflecting real uncertainty; `state_store()` only accepts `start`, `stop`, `detach`, so attach is indirect through boot on detached state; comments still mention “default” coredump but implementation uses `"enabled"`.
- Study notes: compare with debugfs: sysfs is the policy/control interface, debugfs is the diagnostics interface.
