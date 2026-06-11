# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/tcflower.c

Source group: `group-002372-3662a40d7cab`
Grouped report: `Docs/researches/groups/group-002372-3662a40d7cab_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/tcflower.c`
- **Purpose:** Minimal tc flower offload path onto mv88e6xxx TCAM, currently for basic IPv4 key matching plus `TRAP` action.
- **Key symbols:** `mv88e6xxx_flower_parse_key()` supports only `BASIC`, `CONTROL`, and `IPV4_ADDRS` dissector keys; `mv88e6xxx_cls_flower_add/del()` manage TCAM entries keyed by classifier cookie; `mv88e6xxx_flower_teardown()` frees software state.
- **Dependencies/integration:** Consumes Linux flow dissector/action APIs, DSA upstream-port discovery, TCAM APIs from `tcam.c`, and `mv88e6xxx_has_tcam(chip)`.
- **Risks:** Action support is intentionally narrow (`FLOW_ACTION_TRAP` only); ingress argument is unused; teardown only frees list nodes and does not visibly flush hardware entries here.
- **Study notes:** Good place to see the software-to-hardware mapping: parsed packet fields become `frame_data/frame_mask`, source port vector becomes `spv/spv_mask`, and trap becomes DPV replacement to CPU port.
