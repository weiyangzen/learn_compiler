# Research: sources/bpf-next/drivers/net/dsa/qca/qca8k-8xxx.c

Source group: `group-002374-c6a3426d862a`
Grouped report: `Docs/researches/groups/group-002374-c6a3426d862a_research.md`

## `sources/bpf-next/drivers/net/dsa/qca/qca8k-8xxx.c`
Purpose: probe/runtime implementation for the QCA8327/QCA8328/QCA8334/QCA8337 family, including MDIO and management-Ethernet register access, CPU-port configuration, PCS support, internal MDIO bus exposure, and DSA ops wiring.

- Important symbols: `qca8k_split_addr`, `qca8k_set_page`, `qca8k_read_eth/write_eth`, `qca8k_read_mii/write_mii`, `qca8k_mdio_register`, `qca8k_setup`, `qca8k_phylink_*`, `qca8k_pcs_ops`, `qca8k_sw_probe`.
- Access paths: two register transports exist. Legacy access uses paged MII transactions; preferred fast path uses management Ethernet packets over the CPU conduit when available. `qca8k_regmap_update_bits()` tries Ethernet first, then MII.
- Dependencies: DSA, phylink/PCS, regmap, GPIO reset, tag_qca infrastructure, OF parsing, internal/common helpers from `qca8k.h` and `qca8k-common.c`.
- Integration role: this is the family-specific top level. It builds the `regmap`, detects switch ID, registers DSA, and installs DSA/phylink callbacks.
- CPU/PHY topology: ports 0 and 6 are CPU-capable; ports 1-5 are internal PHY/user ports. Internal MDIO bus setup refuses mixed “internal PHY via MDIO master” and “external passthrough MDIO” configurations.
- Phylink/PCS: supports RGMII and SGMII on CPU ports, plus `1000BASE-X` on port 6. `qca8k_pcs_config()` toggles SerDes autoneg and mode in `QCA8K_REG_SGMII_CTRL`.
- Management Ethernet: `qca8k_rw_reg_ack_handler` and `qca8k_mib_autocast_handler` parse special QCA-tagged control packets received from the conduit. Conduit availability is tracked via `conduit_state_change`.
- Setup flow: config parsing, MDIO bus setup, package/power strap fixups, optional LED setup, PCS init, CPU-port enable, MIB enable, default lookup membership, QCA header mode, unknown-frame trap-to-CPU, optional HOL fixup for QCA8337, MTU defaulting, FDB flush.
- Power management: suspend/resume only toggles ports recorded in `port_enabled_map`, then delegates to generic DSA suspend/resume.
- Risks: Ethernet management path is concurrency-heavy and sequence-number based; failure to receive matching acks falls back but may add latency. Several paths ignore return values from helper writes after best-effort cleanup. Hardware-specific conditions are embedded in DT parsing and switch revision checks.
- Study notes: this file handles transport/orchestration; bridge/FDB/VLAN/LAG logic lives mostly in `qca8k-common.c`.
