# Research: sources/bpf-next/drivers/platform/x86/lenovo/wmi-capdata.h

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/lenovo/wmi-capdata.h`
- Purpose: Shared ABI/header for the Lenovo capdata driver family.
- Important symbols: support bits `LWMI_SUPP_VALID/GET/SET`; attribute ID masks; data structs `capdata00`, `capdata01`, `capdata_fan`; binder struct `lwmi_cd_binder`.
- Dependencies/integration: Included by `wmi-capdata.c` and consumers like `wmi-other.c`. Exposes the component-binding entrypoint and typed lookup helpers.
- Risks: The binder callback explicitly says the passed fan list pointer is callback-scoped and must not be retained; misuse would create lifetime bugs.
- Study notes: Attribute IDs are bitfield-composed across device/feature/mode/type, and that layout drives all cross-driver lookups.
