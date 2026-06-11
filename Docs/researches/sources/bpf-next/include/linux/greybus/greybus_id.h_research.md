# Research: sources/bpf-next/include/linux/greybus/greybus_id.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/greybus/greybus_id.h`
- Purpose: device-ID match table format for Greybus bundle drivers.
- Important symbols/config: `struct greybus_bundle_id` contains `match_flags`, vendor/product/class, and aligned `driver_info`; match bits are `GREYBUS_ID_MATCH_VENDOR`, `...PRODUCT`, `...CLASS`.
- Dependencies/integration: used by `greybus_driver.id_table` and companion macros in `greybus.h`.
- Risks: alignment of `driver_info` matters for mod_devicetable-style consumers.
- Study notes: this is a small ABI header analogous to other Linux bus ID tables.
