# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_vcap_impl.c

Source group: `group-002592-521b2b087bae`
Grouped report: `Docs/researches/groups/group-002592-521b2b087bae_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_vcap_impl.c`
Purpose: LAN966x binding layer between generic VCAP APIs and LAN966x ACL hardware, covering instance layout, cache I/O, move/update commands, default rule fields, and init/deinit. Important symbols: `lan966x_vcap_inst_cfg` defines ES0/IS1/IS2 capacity and chain-ID ranges; `lan966x_vcap_ops` wires callbacks into generic `vcap_control`; `lan966x_vcap_validate_keyset()` derives allowed keysets from per-port register config; `lan966x_es0_*_esdx_counter()` handles the special ES0 counter path. Dependencies/integration: uses `lan_rd/lan_wr/lan_rmw`, `vcap_api*`, debugfs helpers, `lan966x_vcaps` metadata, and per-port register blocks like `ANA_VCAP_S1_CFG`, `ANA_VCAP_S2_CFG`, `REW_PORT_CFG`. Risks/study notes: update completion errors are only polled, not surfaced; ES0 counters have undocumented ISDX behavior noted in comments; `readx_poll_timeout()` return value is ignored; default field insertion quietly constrains ingress/egress port matching and lookup selection.
