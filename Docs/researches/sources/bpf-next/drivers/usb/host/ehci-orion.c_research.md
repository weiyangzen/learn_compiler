# Research: sources/bpf-next/drivers/usb/host/ehci-orion.c

Source group: `group-003432-bf1bc67d02f5`
Grouped report: `Docs/researches/groups/group-003432-bf1bc67d02f5_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-orion.c`
- Purpose/key symbols: Marvell Orion/Armada/AC5 EHCI glue with optional clock gating, MBUS window programming, custom PHY tuning (`orion_usb_phy_v1_setup()`), and an override reset path `ehci_orion_drv_reset()` that may program `USB_SBUSCFG_DEF_VAL` after reset for Armada 3700. DMA mask is selected per compatible through OF match data (`32-bit` vs `34-bit`).
- Dependencies/integration/risks: Integrates with Marvell MBUS DRAM info, optional legacy platform data (`orion_ehci_data`), DT compatibles, and core PM helpers. Risks include many magic register writes from errata/guidelines, polling loops with no timeout around controller reset, and behavior differences between DT and non-DT probe paths for PHY version selection.
