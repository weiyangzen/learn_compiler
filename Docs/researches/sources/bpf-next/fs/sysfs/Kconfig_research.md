# Research: sources/bpf-next/fs/sysfs/Kconfig

Source group: `group-003674-51232196758d`
Grouped report: `Docs/researches/groups/group-003674-51232196758d_research.md`

## `sources/bpf-next/fs/sysfs/Kconfig`
- Purpose: Kconfig entry for enabling the sysfs virtual filesystem.
- Important symbols/configuration: `config SYSFS`, default `y`, `select KERNFS`, optional prompt only under `EXPERT`.
- Dependencies: kernfs backend; boot/user-space assumptions about `/sys`.
- Integration role: gates build of sysfs implementation and documents operational effects, including root partition discovery and hotplug/device management.
- Risks: disabling can break user space and some boot flows; help text explicitly warns embedded-only space-saving use case.
- Study notes: useful for understanding why sysfs is effectively mandatory on general-purpose kernels.
