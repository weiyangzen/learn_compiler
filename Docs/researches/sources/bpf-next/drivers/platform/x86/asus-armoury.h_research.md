# Research: sources/bpf-next/drivers/platform/x86/asus-armoury.h

Source group: `group-003080-01b4349b2339`
Grouped report: `Docs/researches/groups/group-003080-01b4349b2339_research.md`

## `sources/bpf-next/drivers/platform/x86/asus-armoury.h`
- Purpose: macro/header layer for generating Armoury sysfs attribute groups plus the large DMI power-limit database used by `asus-armoury.c`.
- Important symbols: generic helpers `armoury_attr_uint_store()` / `armoury_attr_uint_show()` declarations; attribute-construction macros such as `ASUS_ATTR_GROUP_BOOL_RW`, `ASUS_ATTR_GROUP_ENUM`, and `ASUS_ATTR_GROUP_ROG_TUNABLE`; data structs `power_limits` and `power_data`; giant `power_limits[]` DMI table keyed by board name.
- Dependencies: sysfs/kobject infrastructure, DMI, platform types; implicit dependencies on symbols that are not declared here but must exist in the including C file (`struct rog_tunables`, `get_current_tunables()`, `enum_type_show()`, `int_type_show()`).
- Integration role: effectively a private code-generation and data header for the implementation file. It centralizes repetitive sysfs boilerplate and per-board power envelopes/defaults.
- Risks: despite the comment suggesting reuse, this header contains substantial non-inline data and macros tightly coupled to one implementation unit; including it from multiple C files would duplicate the large `power_limits[]` object and require matching hidden symbols.
- Study notes: all limit fields are `u8`, so the tunable range model is byte-sized. The DMI table is the real policy source for which power knobs appear and what min/default/max values userspace sees.
