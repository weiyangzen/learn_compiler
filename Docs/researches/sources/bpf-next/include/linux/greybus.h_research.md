# Research: sources/bpf-next/include/linux/greybus.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/greybus.h`
- Purpose: top-level Greybus kernel API, bus integration, and driver registration surface.
- Important symbols/config: Greybus version macros, ID match macros (`GREYBUS_DEVICE`, `GREYBUS_DEVICE_CLASS`), CPort limits, `struct greybus_driver` with `probe`/`disconnect` and id table, helper accessors `greybus_set_drvdata()`/`greybus_get_drvdata()`, registration helpers and `module_greybus_driver()`.
- Dependencies/integration: aggregates most Greybus subsystem headers (`manifest`, `hd`, `svc`, `control`, `module`, `interface`, `bundle`, `connection`, `operation`) and exports bus/device types.
- Risks: this is central glue; many symbols only make sense in-kernel under `__KERNEL__`; version macros are protocol-facing and must stay aligned with the specification.
- Study notes: `cport_id_valid()` shows host-device `num_cports` is authoritative for runtime CPort bounds.
