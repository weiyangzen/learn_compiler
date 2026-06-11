# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_tc_flower.c

Source group: `group-002591-dbc6573949f4`
Grouped report: `Docs/researches/groups/group-002591-dbc6573949f4_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_tc_flower.c`
- Purpose: flower classifier offload translation into VCAP rules, including dissector parsing, action validation, rule chaining, and stats lookup.
- Important symbols: `LAN966X_FORCE_UNTAGED`, the custom dissector handlers for control/basic/VLAN/CVLAN, `lan966x_tc_flower_action_check()`, `lan966x_tc_add_rule_link_target()`, `lan966x_tc_add_rule_link()`, and the add/del/stats entrypoints.
- Dependencies/configuration: VCAP core/client/TC helper APIs, flow dissector/action APIs, and chain metadata from `vcap_control` / `vcap_admin`.
- Integration role: this is the main programmable ACL path for TC flower, mapping Linux matches and a narrow action subset onto IS1/IS2/ES0 hardware lookups and actionsets.
- Risks/study notes: action support is intentionally narrow in this file (`TRAP`, `GOTO`, `VLAN_POP`); goto must be the last action unless the chain is terminal; protocol parsing behavior depends on VCAP type, e.g. some EtherTypes become dedicated key bits instead of literal `ETYPE` matches; ES0 counters are coupled to rule ID via `VCAP_AF_ESDX`.
