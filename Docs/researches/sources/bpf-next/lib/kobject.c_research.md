# Research: sources/bpf-next/lib/kobject.c

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/kobject.c`
- Purpose: core lifecycle, naming, sysfs registration, hierarchy, kset membership, and namespace support for `struct kobject`/`struct kset`.
- Important symbols/config: `kobject_init/add/del/get/put`, `kobject_set_name[_vargs]`, `kobject_rename`, `kobject_move`, `kobject_create_and_add`, `kset_register/unregister/create_and_add`, namespace registration helpers (`kobj_ns_type_register`, `kobj_ns_grab_current`, etc.); `CONFIG_DEBUG_KOBJECT_RELEASE` enables delayed cleanup.
- Dependencies: sysfs/kernfs, kref, slab/string helpers, random delay support, uevent layer, namespace ops.
- Integration role: central object model beneath sysfs-visible kernel subsystems and device hierarchy composition.
- Risks: callers must supply a valid `ktype` with a release method or risk leaks/use-after-free patterns. Sysfs state, uevent state, parent refs, and kset membership are tightly coupled; partially initialized objects still require `kobject_put()`.
- Study notes: names containing `/` are duplicated and rewritten to `!`; `create_dir()` both creates sysfs entries and turns on child namespace filtering when required.
