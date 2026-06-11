# Research: sources/bpf-next/drivers/phy/marvell/phy-armada375-usb2.c

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/marvell/phy-armada375-usb2.c`
- Purpose: Armada 375 USB cluster PHY selector. It does not tune a PHY directly; it switches the shared cluster control bit so the single underlying USB2 PHY is routed for USB2 or USB3 controller usage.
- Important symbols/configuration: `struct armada375_cluster_phy`, `armada375_usb_phy_init()`, `armada375_usb_phy_xlate()`, `USB2_PHY_CONFIG_DISABLE`. Xlate interprets phandle args as `PHY_TYPE_USB2` or `PHY_TYPE_USB3`.
- Dependencies/integration: One MMIO register block, generic PHY, DT phandle consumers that declare which controller type wants the shared PHY.
- Risks/study notes: Only one consumer/mode is allowed. The driver enforces this at xlate time and returns `-EBUSY` for a second USB2 claimant but `-ENODEV` for USB3 because that path is optional in common consumers.
