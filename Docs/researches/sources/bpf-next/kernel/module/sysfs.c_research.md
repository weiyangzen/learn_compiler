# Research: sources/bpf-next/kernel/module/sysfs.c

Source group: `group-003922-40f6d4a308d6`
Grouped report: `Docs/researches/groups/group-003922-40f6d4a308d6_research.md`

## `sources/bpf-next/kernel/module/sysfs.c`
- Purpose: create and tear down `/sys/module/<name>` state, including section addresses, notes, holders, parameters, and modinfo attributes.
- Important symbols: section attribute builders `add_sect_attrs()`/`remove_sect_attrs()`, note builders `add_notes_attrs()`/`remove_notes_attrs()`, usage-link helpers `add_usage_links()`/`del_usage_links()`, modinfo helpers `module_add_modinfo_attrs()`/`module_remove_modinfo_attrs()`, public `mod_sysfs_setup()`, `mod_sysfs_teardown()`, `init_param_lock()`.
- Behavior: under `CONFIG_KALLSYMS`, exports loaded section addresses as binary sysfs files and note sections as readable blobs; builds only the modinfo attrs whose `test()` passes.
- Dependencies/integration: driven from `main.c` after parameter parsing; relies on `module_kset`, shared modinfo descriptors from `main.c`, and dependency links from `module_use`.
- Risks/study notes: teardown order matters because sysfs objects can outlive casual assumptions; `mod_kobject_put()` waits synchronously for kobject release.
