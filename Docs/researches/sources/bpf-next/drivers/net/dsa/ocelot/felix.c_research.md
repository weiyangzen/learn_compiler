# Research: sources/bpf-next/drivers/net/dsa/ocelot/felix.c

Source group: `group-002373-61ecee5b3fed`
Grouped report: `Docs/researches/groups/group-002373-61ecee5b3fed_research.md`

## `sources/bpf-next/drivers/net/dsa/ocelot/felix.c`
- Purpose: shared DSA library for Ocelot-compatible switches using either NPI-based tagging or the software-defined `ocelot-8021q` tag protocol. It adapts generic DSA callbacks to the lower-level `struct ocelot` switch library.
- Important symbols/configuration:
  - Tagging abstraction lives in `struct felix_tag_proto_ops`, with two implementations:
    - `felix_tag_npi_proto_ops` for native NPI/CPU-port extraction.
    - `felix_tag_8021q_proto_ops` for VCAP-based software tagging.
  - `felix_change_tag_protocol()` is the key state transition path; it sets up protocol-specific resources, migrates MDB/host-flood state, and tears down the old protocol.
  - `felix_tag_8021q_vlan_add_{rx,tx}()` install VCAP ES0/IS1/IS2 rules for CPU-source identification and TX redirection/untagging.
  - DSA-facing operations are mostly thin wrappers over `ocelot_*` helpers: FDB/MDB, bridge/LAG, VLAN, phylink, stats, timestamping, policers, mirrors, devlink shared buffer, MRP, QoS, host flooding.
  - `felix_setup()` initializes regmaps/ports via `felix_init_structs()`, resets and initializes the `ocelot` core, optional PTP, IRQs, devlink SB, and the initial tag protocol.
- Dependencies:
  - Heavy dependency on the `soc/mscc/ocelot` library, VCAP APIs, DSA core, phylink, PTP helpers, devlink SB helpers, tc-flower/policer/mirror infrastructure, and tagger support (`linux/dsa/8021q.h`, `linux/dsa/ocelot.h`).
  - `felix_info` from `felix.h` injects chip-specific regmaps, ops, quirks, and callbacks.
- Integration role:
  - This file is the reusable DSA front-end used by PCI Felix, external Ocelot, and Seville drivers.
  - `felix_register_switch()` is the exported entry point for those wrappers.
- Risks:
  - Tag protocol switching is complex and touches shared hardware state (traps, host flood masks, MDB migration); partial failure paths matter.
  - `felix_update_tag_8021q_rx_rules()` assumes existing ES0 rules are found and dereferences them without a visible null-check.
  - `felix_mrp_del()` calls `ocelot_mrp_add()` instead of a delete helper; based only on visible code, this looks suspicious and worth verification.
  - `felix_check_xtr_pkt()` uses a special “no extraction IRQ” workaround with duplicate PTP delivery paths; that logic is subtle and timing-sensitive.
- Study notes:
  - The file cleanly separates “protocol-specific resource setup” from “shared consequences of protocol choice”.
  - `felix_classify_db()` shows how the Ocelot library collapses standalone and bridge databases into VID/bridge-dev semantics.
  - CPU-port behavior differs significantly between NPI and `ocelot-8021q`, especially for flooding, trap destinations, and HSR support.
