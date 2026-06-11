# Research: sources/bpf-next/samples/kobject/kobject-example.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/kobject/kobject-example.c`
- Purpose: minimal sysfs sample that creates `/sys/kernel/kobject_example` with three integer attributes.
- Key symbols: `foo_show/store`, shared `b_show/store`, `attrs[]`, and `attr_group`; init uses `kobject_create_and_add()` under `kernel_kobj`, then `sysfs_create_group()`.
- Dependencies/integration: relies on the simple `kobj_attribute` interface instead of custom `ktype`.
- Risks/study notes: good baseline for plain sysfs attributes; `b_show/store` dispatch by attribute name string, which is simple but less type-safe than separate handlers.
