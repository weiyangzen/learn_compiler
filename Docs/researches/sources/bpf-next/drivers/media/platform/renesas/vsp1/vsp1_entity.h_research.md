# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_entity.h

Source group: `group-002204-3a9a737aab07`
Grouped report: `Docs/researches/groups/group-002204-3a9a737aab07_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_entity.h`
This header defines the generic entity model: entity types, routing metadata, operation callbacks, and `struct vsp1_entity` with pads, links, active state, and pipeline membership. It is the key schema for reading any VSP1 block implementation because almost every `.c` file fills in these fields and callbacks.
