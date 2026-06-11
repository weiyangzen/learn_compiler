# Research: sources/bpf-next/include/linux/mtd/concat.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/mtd/concat.h`
- API for concatenating multiple MTD devices into a single logical MTD and for managing DT-described “virtual concat” sets.
- Important symbols: `struct mtd_concat`, `mtd_concat_create()` / `mtd_concat_destroy()`, and the `mtd_virt_concat_*` management helpers.
- Integration role: lets higher-level storage stacks treat multiple flash devices/partitions as one continuous address space.
- Risks/study notes: `struct mtd_concat` uses a flexible array of subdevice pointers, so allocation sizing matters. The virtual-concat helpers suggest a multi-stage discovery/add/join lifecycle that can become fragile if component devices appear or disappear dynamically.
