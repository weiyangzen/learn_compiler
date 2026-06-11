# Research: sources/bpf-next/drivers/net/ethernet/smsc/smsc911x.c

Source group: `group-002651-d283b964690e`
Grouped report: `Docs/researches/groups/group-002651-d283b964690e_research.md`

## `sources/bpf-next/drivers/net/ethernet/smsc/smsc911x.c`
- Purpose: platform-driver implementation for SMSC LAN911x/LAN921x/LAN922x/LAN9250 chips, covering probe/remove, register access, PHY/MDIO, NAPI RX, TX FIFO handling, EEPROM/ethtool, power management, and device-specific workarounds.
- Important symbols/configuration: `struct smsc911x_data` is the driver state; `struct smsc911x_ops` selects normal vs shifted register access; `smsc911x_reg_read/write` serialize MMIO with `dev_lock`; `smsc911x_mac_read/write` serialize indirect MAC CSR access with `mac_lock`; `smsc911x_probe_config()` consumes firmware properties such as `reg-io-width`, `reg-shift`, `smsc,irq-active-high`, `smsc,irq-push-pull`, and PHY forcing flags; `generation` gates chip-family workarounds.
- Dependencies: Linux platform bus, regulator and clock frameworks, runtime PM, GPIO descriptors, PHYLIB/MDIO, NAPI, ethtool, OF/ACPI/property APIs. Register constants and debug hooks come from the local `smsc911x.h`.
- Integration role: this is the operational core for the SMSC911x family. It maps firmware/platform description into bus access mode, validates chip identity with `BYTE_TEST` and `ID_REV`, manages runtime power, exposes a `net_device`, and mediates between MAC/PHY state and Linux networking callbacks.
- Risks: many operations depend on polling loops with short fixed timeouts (`MAC_CSR_CMD`, EEPROM, reset, IRQ self-test). Older chip revisions require deferred multicast/MAC updates while RX is stopped, which is easy to break. Open/stop paths tightly couple IRQ allocation, PHY connect/disconnect, NAPI, and runtime PM. Several paths assume hardware-specific read-after-write quirks and will fail noisily or return invalid data if ordering changes.
- Study notes: read in this order: register access abstraction, reset/init path (`smsc911x_init`, `smsc911x_soft_reset`), MDIO/PHY setup, IRQ/NAPI RX flow, TX path, then probe/open/stop. The file’s main theme is “family support via workarounds,” not a clean generic NIC core.
