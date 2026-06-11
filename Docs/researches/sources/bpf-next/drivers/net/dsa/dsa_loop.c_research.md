# Research: sources/bpf-next/drivers/net/dsa/dsa_loop.c

Source group: `group-002365-8f2f2bff162d`
Grouped report: `Docs/researches/groups/group-002365-8f2f2bff162d_research.md`

## `sources/bpf-next/drivers/net/dsa/dsa_loop.c`
- Purpose: mock/loopback DSA driver used for exercising DSA infrastructure with a fake MDIO-backed switch model.
- Important symbols/config:
  `struct dsa_loop_priv`, `struct dsa_loop_port`, VLAN table `vlans[]`, fake PHY MIB counters, and `dsa_loop_driver` ops.
  Module init creates a synthetic MDIO switch device on `fixed-0` and several fixed PHYs.
- Dependencies: DSA core, MDIO/fixed PHY infrastructure, bridge/VLAN APIs, devlink resource helpers, and a host netdev named by platform data (`eth0` here).
- Integration role: test scaffold rather than production hardware support; exposes basic bridge/VLAN/MTU/phylink callbacks and records PHY access statistics.
- Risks:
  behavior is intentionally skeletal: many ops only log and update simple software state.
  global statics `phydevs[]` and `switch_mdiodev` make this a singleton-style test driver.
  successful probe depends on a fixed PHY bus and an `eth0` netdev existing.
- Study notes: good entry point for understanding DSA callback expectations without vendor register complexity. Devlink resource usage for the VLAN table is also easy to follow here.
