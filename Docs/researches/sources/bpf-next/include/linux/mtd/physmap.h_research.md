# Research: sources/bpf-next/include/linux/mtd/physmap.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/physmap.h`
- Purpose: platform-data contract for the generic `physmap` mapping driver.
- Key symbols: `struct physmap_flash_data` with bus width, init/exit/VPP callbacks, partition lists, PFOW base, and probe type strings.
- Dependencies/integration: board files hand this to `drivers/mtd/maps/physmap.c` to bind mapped flash to map/chip drivers. Risk/study notes: `probe_type` and `part_probe_types` decide downstream detection/parsing behavior, so this is a policy-heavy bridge rather than just static geometry.
