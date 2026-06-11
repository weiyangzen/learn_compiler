# Research: sources/bpf-next/include/linux/kobject.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/kobject.h`
- Purpose: central kernel object infrastructure header for reference-counted objects, sysfs representation, namespace hooks, and uevent emission.
- Important symbols/config: core types are `struct kobject`, `struct kobj_type`, `struct kset`, `struct kobj_attribute`, `struct kobj_uevent_env`, and `enum kobject_action`. Global sysfs anchor objects include `kernel_kobj`, `mm_kobj`, `hypervisor_kobj`, `power_kobj`, and `firmware_kobj`.
- Integration role: subsystems embed `struct kobject` in their own objects, provide release/sysfs hooks via `struct kobj_type`, optionally group instances into `kset`s, and notify userspace with `kobject_uevent*()`.
- Risks/study notes: lifecycle is delicate: `release` is mandatory via `kobj_type`, `kref` ownership is central, and the state bitfields track init/sysfs/uevent progress. This header is also namespace-aware via `kobject_ns.h`. The comments explicitly warn readers to study the documentation before use, which is justified by the easy-to-leak/easy-to-UAF nature of kobject misuse.
