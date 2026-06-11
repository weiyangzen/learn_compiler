# Research: sources/bpf-next/drivers/firmware/memmap.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/memmap.c`
Purpose: maintain a firmware memory-map list and publish entries under `/sys/firmware/memmap`. Important symbols are `struct firmware_map_entry`, the `map_entries` and `map_entries_bootmem` lists, add/remove/find helpers, sysfs attribute plumbing, and `firmware_memmap_init()` late initcall. Dependencies: kobject/kset/sysfs infrastructure, memblock for early allocations, and memory-hotplug lifecycle. Integration role: common firmware-memory bookkeeping used by early boot code and hotplug paths. Risks/study notes: bootmem-allocated entries are never freed and are recycled on hot-add; end addresses are stored internally as inclusive (`end - 1`), so callers must respect the exclusive-end API.
