# Research: sources/bpf-next/drivers/counter/counter-sysfs.c

Source group: `group-001214-7c34821f61e1`
Grouped report: `Docs/researches/groups/group-001214-7c34821f61e1_research.md`

## `sources/bpf-next/drivers/counter/counter-sysfs.c`
Purpose: synthesizes the generic sysfs view of Counter devices, signals, counts, synapses, extensions, and `*_available` metadata. Important symbols are the `counter_attribute`/`counter_attribute_group` builders, per-type show/store handlers (`counter_comp_u8/u32/u64_*`, array handlers), `counter_sysfs_exts_add()`, and `counter_sysfs_add()`. It depends heavily on `struct counter_comp` callback unions, devm allocation, generated enum/string tables, and the shared `counter->events` FIFO for `events_queue_size`. Integration role: this is the userspace control plane for most Counter drivers, automatically projecting driver-populated descriptors into sysfs. Risks/study notes: permissions and handler selection are inferred mostly from `device_*` callback presence even for signal/count scopes, so correctness depends on how `counter_comp` unions are populated; array extensions are expanded into per-element attributes with flattened component IDs.
