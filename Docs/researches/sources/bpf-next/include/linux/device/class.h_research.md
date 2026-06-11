# Research: sources/bpf-next/include/linux/device/class.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/device/class.h`
- Purpose: class-layer driver-core API and `struct class` definition.
- Important symbols/config: `struct class`, class/device iteration helpers, class compatibility layer, class and class-attribute registration helpers, and `class_interface`.
- Dependencies/integration: offers higher-level grouping above buses for user-visible device categories and sysfs layout.
- Risks/study notes: class callbacks like `devnode`, `namespace`, and ownership hooks affect userspace-visible paths and permissions. `class_compat` exists for legacy link compatibility, suggesting migration/compat burden in consumers.
