# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/chip.c

Source group: `group-002370-1cfd5a74ecc7`
Grouped report: `Docs/researches/groups/group-002370-1cfd5a74ecc7_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/chip.c`

- Purpose: main control plane for Marvell `mv88e6xxx` DSA switches. It owns probe/remove, switch detection, reset/setup/teardown, IRQ and polling fallback, MDIO bus registration, phylink MAC hooks, VLAN/FDB/MDB/LAG/bridge offload logic, ethtool stats/regs/eeprom access, mirroring, TCAM/PTP/devlink integration, and the per-family capability dispatch tables.
- Important symbols:
  - Low-level access and locking: `mv88e6xxx_read`, `mv88e6xxx_write`, `mv88e6xxx_wait_mask`, `assert_reg_lock`.
  - IRQ path: `mv88e6xxx_g1_irq_*`, `mv88e6xxx_irq_poll_*`; G1 sub-IRQs are mapped via an `irq_domain` and can fall back to kthread polling when no parent IRQ exists.
  - Port/phylink path: `mv88e6xxx_get_caps`, `mv88e6xxx_mac_*`, `mv88e6xxx_port_setup_mac`, and many family-specific `*_phylink_get_caps` helpers. Interface capability exposure is derived from cached `cmode`, runtime serdes inspection, and internal-PHY knowledge.
  - Switch tables/state machines: VTU/STU/ATU helpers such as `mv88e6xxx_vtu_walk`, `mv88e6xxx_port_vlan_join/leave`, `mv88e6xxx_port_db_load_purge`, `mv88e6xxx_mst_get/put`.
  - Setup pipeline: `mv88e6xxx_setup`, `mv88e6xxx_setup_port`, `mv88e6xxx_switch_reset`, `mv88e6xxx_register_switch`.
  - Family abstraction: many `static const struct mv88e6xxx_ops ...` tables plus `mv88e6xxx_table[]` of per-model descriptors; these are the core dispatch/config mechanism for silicon differences.
- Configuration/modeling:
  - `mv88e6xxx_table[]` encodes chip identity and limits: port count, internal PHY range, valid VID/SID/FID ranges, GPIO/TCAM/PTP support, addressing mode, IRQ counts, stats bank layout, and ops table.
  - Default tag mode is selected at probe from `edsa_support`; runtime changes go through `mv88e6xxx_change_tag_protocol`.
  - Hardware behavior is heavily feature-gated by `chip->info->ops` presence, not by `if (family == ...)` except where absolutely needed.
- Dependencies visible here:
  - Linux DSA/phylink/ethtool/netdevice/bridge/switchdev APIs provide the upper integration contract.
  - Internal submodules used through included headers and ops hooks: `global1`, `global2`, `port`, `phy`, `serdes`, `ptp`, `hwtstamp`, `tcam`, `tcflower`, `devlink`, `smi`.
  - MDIO/OF/GPIO infrastructure is used for bus creation, DT matching, reset GPIO handling, and IRQ wiring.
- Integration role:
  - This file is the hub that turns family-specific register helpers into one `dsa_switch_ops` implementation (`mv88e6xxx_switch_ops`) and one `phylink_mac_ops` implementation.
  - Family-specific source files are expected to implement the register operations named in the ops tables; `chip.c` orchestrates them into consistent lifecycle and policy behavior.
  - Probe flow is: compatibility hint -> allocate chip -> detect addressing mode/model -> reset -> init IRQ controllers -> register DSA switch. Setup flow then builds MDIO, VTU/STU, per-port state, PHY/PTP/stats/TCAM/devlink.
- Risks and subtle points:
  - Locking is critical: most register access requires `reg_lock`; IRQ setup/free carefully drops the lock around `request_threaded_irq`/`free_irq` to avoid recursion.
  - Concurrency around VLAN/FDB deletion is explicitly handled by `dsa_flush_workqueue()` before VTU removal; missing that elsewhere would risk ATU/FID races.
  - Feature matrix complexity is high: silent `-EOPNOTSUPP` fallbacks are common and behavior varies materially by family and by port.
  - Some behavior relies on undocumented or permissive assumptions, e.g. undocumented EDSA support warning, permissive automedia capability exposure on `6390X`, magic errata writes for `6320/6390`.
  - Broadcast flooding, PVT mapping, bridge offload, and LAG trunk masks interact across local and cross-chip paths; these are easy regression areas.
- Study notes:
  - Read this file in layers: `mv88e6xxx_info`/`mv88e6xxx_ops` tables first, then `mv88e6xxx_setup`, then one subsystem at a time: phylink, VTU/ATU/STU, stats, IRQs.
  - The most important architectural pattern is “generic policy in `chip.c`, silicon-specific mechanics in ops callbacks”.
  - For behavior questions, trace from DSA callback in `mv88e6xxx_switch_ops` to generic helper to the final `chip->info->ops->...` implementation.
