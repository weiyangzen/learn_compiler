# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/platform.h

Source group: `group-001983-37dc663a66a9`
Grouped report: `Docs/researches/groups/group-001983-37dc663a66a9_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/platform.h`
- Purpose: schema and encoding header for the binary platform configuration format and scratch-register field layouts.
- Important symbols/config: table-type enums (`PLATFORM_CONFIG_*_TABLE`), per-table field enums, `struct platform_config`, `struct platform_config_data`, `struct platform_config_cache`, port-type/speed/width/MTU/tuning enums, and a large set of shift/mask macros for integrated scratch fields and preset encodings.
- Dependencies/integration: `platform.c` consumes these enums and masks to interpret firmware/EEPROM blobs and integrated scratch registers. This header is effectively ABI documentation for the platform config blob format visible to firmware/build tooling.
- Risks: changes here are format changes. Field numbers, lengths, and encodings must stay synchronized with whatever generates `hfi1_platform.dat` and EEPROM contents; the code shown does not include versioned parsers beyond `META_VERSION` references.
- Study notes: this is the authoritative place for table and field IDs. The scratch-register bitfield macros also explain what `save_platform_config_fields()` in `platform.c` is extracting.
