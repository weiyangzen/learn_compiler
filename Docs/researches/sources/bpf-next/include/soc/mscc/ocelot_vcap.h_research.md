# Research: sources/bpf-next/include/soc/mscc/ocelot_vcap.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/mscc/ocelot_vcap.h`
- Purpose: main Ocelot VCAP classifier API and data model, defining block metadata, key/action layouts, filter structs, and helper cookie IDs for driver-private rules.
- Important symbols: `struct vcap_props`, `struct vcap_field`, the `VCAP_*` block/type enums, IS1/IS2/ES0 key/action field enums, `struct ocelot_vcap_filter`, typed key unions (`ocelot_vcap_key_ipv4`, `..._arp`, etc.), `struct ocelot_vcap_action`, and filter API functions `ocelot_vcap_filter_add/del/replace`.
- Dependencies: explicit include of `<soc/mscc/ocelot.h>`; also relies on standard kernel types like `bool`, `u8`, `list_head`, `netlink_ext_ack`, and `struct ocelot_policer` via transitive includes.
- Integration role: core abstraction layer between Linux control-plane logic and raw VCAP TCAM packing; other driver code should operate in terms of these structs rather than raw bit offsets.
- Risks: large unions and many enum-indexed field tables mean layout mismatches between this API and the implementation tables are a major correctness hazard. Cookie-generation macros assume stable `num_phys_ports` sizing.
- Study notes: read in layers: block metadata, low-level TCAM cache/update registers, per-block field enums, typed key/action structs, then filter lifecycle APIs.
