# Research: sources/bpf-next/drivers/staging/octeon/ethernet.c

Source group: `group-003342-c9f9c30c70ee`
Grouped report: `Docs/researches/groups/group-003342-c9f9c30c70ee_research.md`

## `sources/bpf-next/drivers/staging/octeon/ethernet.c`
- Purpose: top-level Octeon ethernet driver: module parameters, hardware/global init, per-port netdev creation and mode dispatch, common netdev ops, periodic workers, DT port discovery, and teardown.
- Key symbols: module params (`num_packet_buffers`, `pow_receive_group`, `receive_group_order`, `pow_send_group`, `always_use_pow`, `pow_send_list`, `rx_napi_weight`), global `cvm_oct_device[]`, common helpers (`cvm_oct_common_init/open/stop/...`), `cvm_oct_probe()/remove()`.
- Dependencies/integration: binds to DT compatible `"cavium,octeon-3860-pip"`, initializes FPA/IPD/PKO, configures POW receive groups, creates an optional virtual `pow%d` netdev, and allocates one netdev per hardware port with mode-specific ops.
- Risks: lifecycle spans multiple hardware blocks and delayed works; teardown does not visibly unregister fixed-link registrations created in probe; many mode branches depend on helper APIs returning consistent interface/port topology. Several features are controlled by module params that materially change datapath behavior.
- Study notes: periodic per-port work both polls link-specific hooks and refreshes `ndo_get_stats`; RGMII delay settings are DT-driven and also feed `phy_mode` selection (`RGMII`, `RGMII_ID`, etc.).
