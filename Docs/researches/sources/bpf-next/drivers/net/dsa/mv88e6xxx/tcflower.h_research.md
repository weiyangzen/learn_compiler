# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/tcflower.h

Source group: `group-002372-3662a40d7cab`
Grouped report: `Docs/researches/groups/group-002372-3662a40d7cab_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/tcflower.h`
- **Purpose:** Export header for flower offload entry points.
- **Key symbols:** `mv88e6xxx_cls_flower_add()`, `mv88e6xxx_cls_flower_del()`, `mv88e6xxx_flower_teardown()`.
- **Dependencies/integration:** Intended for DSA/switch driver tc hooks.
- **Risks:** None in header; capability limits are in `tcflower.c`.
- **Study notes:** Small API, but indicates tc offload support is deliberately isolated from the broader port code.
