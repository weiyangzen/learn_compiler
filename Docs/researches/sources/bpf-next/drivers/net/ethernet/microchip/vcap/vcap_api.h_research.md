# Research: sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_api.h

Source group: `group-002596-b550f79cd70d`
Grouped report: `Docs/researches/groups/group-002596-b550f79cd70d_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_api.h`
- Purpose: public core API/model header defining VCAP topology, metadata tables, admin/rule/control objects, callback contracts, and chain-id conventions.
- Important symbols/configuration: chain constants (`VCAP_CID_*`) encode lookup/stage boundaries; `struct vcap_info` is the generated/static model contract for keysets, actionsets, field maps, and typegroups; `struct vcap_admin` models one HW instance and its cache/address space; `struct vcap_operations` is the platform hook surface; `struct vcap_rule` is the client-owned rule payload.
- Dependencies: includes Linux type/list/netdevice headers plus generated `vcap_ag_api.h`, so enum values such as `enum vcap_type`, `enum vcap_key_field`, and `enum vcap_action_field` come from generated model code, not this header.
- Integration role: this file is the stable boundary shared by model data providers, hardware-specific driver glue, debugfs, and client code building rules.
- Risks: structure layout is effectively ABI-like inside the driver stack, especially `vcap_info` map arrays and `vcap_operations`; missing callbacks are fatal because `vcap_api_check()` requires nearly the entire ops table; comments mark `require_cnt_dis` as unused, so consumers should not infer semantics from it.
- Study notes: `sw_count`, `sw_width`, and `act_width` are the key geometry parameters that drive all encoding and placement logic; `vcap_set` uses `type_id` plus `sw_per_item`/`sw_cnt` to describe a keyset/actionset variant.
