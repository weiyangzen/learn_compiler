# Research: sources/bpf-next/drivers/net/usb/smsc95xx.c

Source group: `group-002712-9c0d4a2b4422`
Grouped report: `Docs/researches/groups/group-002712-9c0d4a2b4422_research.md`

## `sources/bpf-next/drivers/net/usb/smsc95xx.c`
- Purpose: `usbnet` driver for SMSC95xx/LAN95xx USB Ethernet chips, with deeper phylib integration than `smsc75xx`: MDIO bus creation, PHY IRQ domain wiring, pause-frame control, checksum offload, EEPROM, multicast, reset, and suspend/WoL.
- Important symbols: `smsc95xx_read_reg()`/`write_reg()` switch between normal and `_nopm` access based on `pm_task`; `smsc95xx_mdio_*` and `smsc95xx_mdiobus_*` expose an MDIO bus; `smsc95xx_reset()` performs chip init and transport tuning; `smsc95xx_set_multicast()` writes `HASHH/HASHL` and `MAC_CR` asynchronously; `smsc95xx_mac_update_fullduplex()` and `smsc95xx_phy_update_flowcontrol()` reconcile PHY state with MAC flow control; `smsc95xx_suspend()`/`resume()` implement feature-dependent WoL/autosuspend; RX/TX packet adaptation is in `smsc95xx_rx_fixup()`/`tx_fixup()`.
- Dependencies: `usbnet`, `smsc95xx.h`, phylib/MDIO, irqdomain/irqchip APIs, ethtool selftests, device-tree MAC lookup, and asynchronous USB control writes.
- Integration role: `bind()` creates the driver private state, IRQ domain, MDIO bus, and PHY attachment; afterwards `usbnet` provides the generic USB dataplane while this file coordinates MAC/PHY state and power management.
- Risks: PM correctness depends on `current == pdata->pm_task` to choose `_nopm` accessors; asynchronous multicast writes can reorder relative to state changes; PHY/IRQ domain setup is nontrivial and teardown-sensitive; WOL filter programming is feature/revision dependent; TX checksum offload contains a hardware workaround for short packets, so framing changes here are fragile.
- Study notes: compared with `smsc75xx`, this family is more phylib-centric. The key control chain is `bind()` -> `mdiobus_register()` -> `phy_connect_direct()` -> link-change callback.
