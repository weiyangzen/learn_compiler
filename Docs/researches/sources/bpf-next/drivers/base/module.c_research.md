# Research: sources/bpf-next/drivers/base/module.c

Source group: `group-001055-e201dd0a96c3`
Grouped report: `Docs/researches/groups/group-001055-e201dd0a96c3_research.md`

## `sources/bpf-next/drivers/base/module.c`
- Purpose: manages sysfs relationships between a driver and its owning module or synthetic built-in module entry.
- Important symbols/config: `module_add_driver()`, `module_remove_driver()`, `make_driver_name()`, `module_create_drivers_dir()`. Creates `module` backlink under the driver kobject and a `drivers/<bus:name>` link under the module kobject.
- Dependencies/integration: uses `lookup_or_create_module_kobject()` for built-in drivers (`drv->mod_name`) and records the resulting `mkobj` in `drv->p->mkobj`.
- Risks: cleanup paths matter because two links are created in different kobjects. Built-in-driver handling depends on `drv->p` private storage already existing. The local mutex only serializes `drivers_dir` creation, not broader driver lifetime.
- Study notes: this file is small but important for sysfs topology; read together with driver core private structures in `drivers/base/base.h` and module kobject code.
