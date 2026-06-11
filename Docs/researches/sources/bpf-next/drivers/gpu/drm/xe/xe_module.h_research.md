# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_module.h

Source group: `group-001840-0e26f3e08653`
Grouped report: `Docs/researches/groups/group-001840-0e26f3e08653_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_module.h`
- Purpose: shared definition of the module parameter state.
- Important symbols/configuration: `struct xe_modparam` fields mirror the registered parameters, including optional `max_vfs` under `CONFIG_PCI_IOV`.
- Dependencies/integration/risks: consumers read global `xe_modparam`; field naming must stay aligned with module parameters in `xe_module.c`.
