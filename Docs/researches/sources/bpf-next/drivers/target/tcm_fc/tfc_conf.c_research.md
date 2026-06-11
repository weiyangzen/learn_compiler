# Research: sources/bpf-next/drivers/target/tcm_fc/tfc_conf.c

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/target/tcm_fc/tfc_conf.c`
- Purpose: configfs-facing fabric registration and object lifecycle for TCM FC.
- Important symbols/config: maintains global `ft_wwn_list` under `ft_lport_lock`; `ft_parse_wwn()`/`ft_format_wwn()` enforce FC WWN naming; `ft_add_wwn()` and `ft_add_tpg()` create configured target identities; `ft_fabric_ops` registers all fabric callbacks and attributes.
- Dependencies: uses configfs, target fabric registration, libfc provider registration, and lport notifier hooks.
- Integration role: binds configured WWNs/TPGs to runtime FC lports and exposes node ACL metadata such as `port_name`, `node_name`, and `tag`.
- Risks: only `tpgt_1` is accepted, which intentionally constrains topology; WWN parsing in strict mode requires canonical lower-case colon-separated names; teardown waits on `synchronize_rcu()` because session/tport lookups are RCU-based.
- Study notes: this file is the control plane. `ft_lport_find_tpg()` is the key join between configfs-defined WWNs and libfc runtime ports.
