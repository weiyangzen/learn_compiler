# Research: sources/bpf-next/samples/kobject/kset-example.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/kobject/kset-example.c`
- Purpose: richer sysfs sample showing custom object type (`foo_obj`), custom attributes, default groups, and membership in a `kset`.
- Key symbols: `struct foo_obj`, `struct foo_attribute`, `foo_sysfs_ops`, `foo_ktype`, `create_foo_obj()`, and `foo_default_attrs_is_visible()` which hides the attribute matching each object’s own name.
- Dependencies/integration: uses `kset_create_and_add()`, `kobject_init_and_add()`, and manual `kobject_uevent(KOBJ_ADD)` for each created object.
- Risks/study notes: this file is the better study target for kobject lifetime and `release()` semantics; cleanup follows `kobject_put()` and relies on the `foo_release()` callback to free memory.
