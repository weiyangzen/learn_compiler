# Research: sources/bpf-next/include/pcmcia/cistpl.h

Source group: `group-003841-c7f766a5d2b3`
Grouped report: `Docs/researches/groups/group-003841-c7f766a5d2b3_research.md`

## `sources/bpf-next/include/pcmcia/cistpl.h`

- Purpose: comprehensive PCMCIA CIS tuple code/structure definitions used to parse configuration information stored on cards.
- Important symbols/configuration: tuple IDs (`CISTPL_*`), many parsed tuple structs (`cistpl_device_t`, `cistpl_config_t`, `cistpl_cftable_entry_t`, LAN/modem/IDE function-extension structs, etc.), `cisparse_t` union, and `tuple_t` iterator buffer descriptor.
- Dependencies: legacy PCMCIA parsing code and drivers reading CIS metadata.
- Integration role: defines the in-memory parse representation for raw tuple streams and subtype-specific payloads.
- Risks/study notes: numerous fixed-size arrays and packed-ish layouts reflect the on-card format; parser code must respect bounds like `CISTPL_MAX_*`; many fields are variable-length or subtype-dependent, especially `funce` payloads.
