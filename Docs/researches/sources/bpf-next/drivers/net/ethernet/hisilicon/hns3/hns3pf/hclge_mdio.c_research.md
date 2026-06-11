# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_mdio.c

Source group: `group-002467-95c7af53a447`
Grouped report: `Docs/researches/groups/group-002467-95c7af53a447_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_mdio.c`
Purpose: PF-side MDIO and PHY integration layer, exposing clause-22 MDIO read/write over firmware commands, registering an MDIO bus, wiring the PHY to the netdev, and offering direct PHY register helpers.

Important symbols/configuration: MDIO bitfield macros (`HCLGE_MDIO_CTRL_*`, `HCLGE_MDIO_PHYID_*`, `HCLGE_MDIO_PHYREG_*`), command payload `struct hclge_mdio_cfg_cmd`, bus callbacks `hclge_mdio_read`/`hclge_mdio_write`, lifecycle helpers `hclge_mac_mdio_config`, `hclge_mac_connect_phy`, `hclge_mac_start_phy`, `hclge_mac_stop_phy`, and low-level `hclge_read_phy_reg`/`hclge_write_phy_reg`.

Dependencies: Linux PHY/MDIO core (`mii_bus`, `phy_device`, `mdiobus_register`, `phy_connect_direct`, `phy_start/stop/disconnect`), Marvell PHY flags, and HNS3 command queue opcodes from `hclge_cmd.h`.

Integration role: this file bridges the driver’s firmware-command transport and Linux phylib. After `hclge_mac_mdio_config`, the PF can use standard PHY infrastructure while still performing actual MDIO transactions through device commands.

Risks: only clause-22 style access is visible here. `phy_connect_direct` hardcodes `PHY_INTERFACE_MODE_SGMII` regardless of `mac->phy_if`, which may be intentional for supported boards but is a notable assumption. Reads/writes bail out if the command queue is disabled, so reset windows can surface as `-EBUSY`.

Study notes: follow the path `hclge_mac_mdio_config` -> `mdiobus_register` -> `mdiobus_get_phy` -> `hclge_mac_connect_phy`. `hclge_mac_adjust_link` is the critical callback that propagates PHY-resolved speed/duplex into MAC and flow-control programming.
