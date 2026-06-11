# Research: sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_api_client.h

Source group: `group-002596-b550f79cd70d`
Grouped report: `Docs/researches/groups/group-002596-b550f79cd70d_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_api_client.h`
- Purpose: client-facing rule-field API. It defines typed key/action payload structs, public rule/counter helpers, and exported query/manipulation functions.
- Important symbols: typed payload structs (`vcap_u1_key`, `vcap_u48_key`, `vcap_u72_action`, etc.) define the memory layout expected by the encoder; `struct vcap_client_keyfield` and `struct vcap_client_actionfield` are the per-field list elements embedded in a rule; helper APIs such as `vcap_rule_add_key_u32()`, `vcap_rule_add_action_u32()`, `vcap_rule_mod_key_u32()`, `vcap_rule_get_counter()` are the intended external entry points.
- Dependencies: extends `vcap_api.h`; includes `flow_offload.h` only for `vcap_set_tc_exterr()`, tying this header to TC offload integration.
- Integration role: this is the practical API used by VCAP clients to allocate rules, populate fields, validate/add them, inspect them back, and manage counters/lookup chaining.
- Risks: the helper surface is intentionally partial; visible wrappers exist only for selected widths (`BIT`, `U32`, `U48`, `U72`, `U128` for keys; `BIT`, `U32`, `U72` for actions), so some field types are not directly constructible through public convenience helpers shown here; callers must respect list ownership because `vcap_free_rule()` frees all attached field nodes.
- Study notes: `enum vcap_bit` is the high-level ternary input for 1-bit key fields; action fields do not carry masks, so action semantics are strictly value-based while key semantics are value/mask-based.
