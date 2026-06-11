# Research: sources/bpf-next/drivers/of/kobj.c

Source group: `group-002940-2955b3dbef62`
Grouped report: `Docs/researches/groups/group-002940-2955b3dbef62_research.md`

## `sources/bpf-next/drivers/of/kobj.c`
- Purpose: sysfs/kobject plumbing for OF nodes and properties.
- Important symbols/config: `of_node_ktype`, `__of_add_property_sysfs()`, `__of_remove_property_sysfs()`, `__of_update_property_sysfs()`, `__of_attach_node_sysfs()`, `__of_detach_node_sysfs()`, helper `safe_name()`.
- Dependencies/integration: relies on `of_kset`, `kobject`/`kernfs`/`sysfs` state, `struct property.attr`, and `of_private.h`; behavior is mostly compiled out when `CONFIG_OF_KOBJ` or `CONFIG_SYSFS` are disabled.
- Risks/study notes: duplicate property names are renamed in sysfs with `#N` suffixes; `security-*` properties intentionally expose zero-length data and mode `0400`; attach/detach paths assume proper node lifetime and `kobj.state_*` state tracking.
