# Research: sources/bpf-next/drivers/staging/octeon/ethernet-mdio.c

Source group: `group-003342-c9f9c30c70ee`
Grouped report: `Docs/researches/groups/group-003342-c9f9c30c70ee_research.md`

## `sources/bpf-next/drivers/staging/octeon/ethernet-mdio.c`
- Purpose: ethtool/PHY glue for Octeon netdevs.
- Key symbols: `cvm_oct_ethtool_ops`, `cvm_oct_ioctl()`, `cvm_oct_adjust_link()`, `cvm_oct_common_stop()`, `cvm_oct_phy_setup_device()`, `cvm_oct_note_carrier()`.
- Dependencies/integration: uses phylib and OF PHY bindings; common open paths in `ethernet.c` call `cvm_oct_phy_setup_device()`, and link-change callbacks update Octeon helper link state and carrier.
- Risks: if `of_phy_connect()` returns `NULL`, code maps it to `-EPROBE_DEFER`, so a permanently missing PHY node may look like deferred probe; no-PHY mode assumes direct MAC link-up.
- Study notes: `cvm_oct_common_stop()` also disables the GMX port before disconnecting PHY and clearing cached link state.
