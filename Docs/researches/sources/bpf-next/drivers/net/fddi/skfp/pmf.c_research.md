# Research: sources/bpf-next/drivers/net/fddi/skfp/pmf.c

Source group: `group-002679-4b7ba8dc515b`
Grouped report: `Docs/researches/groups/group-002679-4b7ba8dc515b_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/pmf.c`
Purpose: Parameter Management Frame GET/SET processing for SMT 7.2, translating on-wire parameters to internal MIB fields and actions.

- Important symbols/functions: `smt_pmf_received_pack`, `smt_build_pmf_response`, `smt_authorize`, `smt_check_set_count`, `smt_add_para`, `smt_set_para`, `smt_get_ptab`; central metadata table `p_tab[]`.
- Dependencies: SMT wire structs (`smt_header`, `smt_para`, specific parameter structs), MIB layouts (`struct fddi_mib*`), event/action hooks (`queue_event`, `smt_action`, `smt_set_mac_opvalues`, `ess_para_change`, `rtm_set_timer`), and local/private features guarded by `ESS`, `SBA`, `SLIM_SMT`, `CONCENTRATOR`.
- Integration role: acts as the control-plane serializer/deserializer between external SMT PMF traffic and the driver’s internal MIB/state machines. It also enforces authorization, set-count matching, parameter access rights, range validation, and action dispatch.
- Key behavior: `p_tab[]` defines parameter number, access mode, MIB offset, and an ad hoc format string for marshaling. `smt_add_para` builds replies from MIB or synthesized condition/event structs; `smt_set_para` validates and applies updates, sometimes queueing reconnects or state-machine events.
- Risks: the custom `p_swap` mini-language is powerful but fragile; encoding/decoding logic depends on exact format strings and endian handling. There are many special cases, private extensions, and parameter-specific side effects. Bad table entries would silently corrupt protocol handling.
- Study notes: start with `p_tab[]`, then compare `smt_add_para` vs `smt_set_para` for one parameter family. Group/index handling for MAC/PATH/PORT parameters is central to understanding request expansion.
