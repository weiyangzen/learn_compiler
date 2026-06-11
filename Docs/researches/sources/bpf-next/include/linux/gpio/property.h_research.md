# Research: sources/bpf-next/include/linux/gpio/property.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/gpio/property.h`
- Purpose: small helper header for expressing GPIO references in property/software-node tables.
- Important symbols/config: `PROPERTY_ENTRY_GPIO()` is an alias to `PROPERTY_ENTRY_REF()` with GPIO-oriented naming; `swnode_gpio_undefined` is an extern sentinel software node.
- Dependencies/integration: builds directly on generic property infrastructure from `<linux/property.h>`.
- Risks: semantics are entirely inherited from property core; this file is just a light alias layer.
- Study notes: valuable as a bridge between GPIO consumer properties and software-node based device modeling.
