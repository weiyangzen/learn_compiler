# Research: sources/bpf-next/drivers/net/usb/smsc75xx.c

Source group: `group-002712-9c0d4a2b4422`
Grouped report: `Docs/researches/groups/group-002712-9c0d4a2b4422_research.md`

## `sources/bpf-next/drivers/net/usb/smsc75xx.c`
- Purpose: `usbnet` driver for SMSC/Microchip LAN7500/LAN7505 USB 2.0 Gigabit Ethernet devices, covering register I/O, PHY management, checksum offload, multicast filtering, EEPROM, suspend/WoL, and reset/init sequencing.
- Important symbols: register helpers `smsc75xx_read_reg()`/`write_reg()` and `_nopm` variants; MDIO helpers `smsc75xx_mdio_read()`/`write()`; EEPROM helpers; dataport RAM access via `smsc75xx_dataport_write()`; `smsc75xx_reset()` is the main hardware init sequence; `smsc75xx_set_multicast()` plus `smsc75xx_deferred_multicast_write()` manage hash filtering; `smsc75xx_suspend()`/`resume()` implement multiple suspend modes and WoL programming; RX/TX data shaping lives in `smsc75xx_rx_fixup()`/`tx_fixup()`.
- Dependencies: `usbnet`, `smsc75xx.h` register map, MII helpers, ethtool EEPROM/WoL APIs, device-tree MAC lookup, workqueues, and non-PM USB command variants for suspend paths.
- Integration role: `smsc75xx_info` supplies `bind`, `reset`, `link_reset`, `status`, packet fixups, and `manage_power`, so `usbnet` handles the generic transport while this file owns chip-specific policy and register programming.
- Risks: initialization and suspend/resume are long ordered register sequences with many failure points; multicast/filter state uses deferred work and has an explicit race comment in `set_features`; private state is stored in `dev->data[0]`, not `driver_priv`; autosuspend/WoL mode selection is complex and easy to regress; RX batching/parser logic is alignment-sensitive.
- Study notes: the most important conceptual split is “generic USB transport in `usbnet`” versus “device register programming here.” Read `smsc75xx_bind()` and `smsc75xx_reset()` together.
