# Research: sources/bpf-next/drivers/net/ethernet/micrel/ks8851_common.c

Source group: `group-002587-522df5b2a47f`
Grouped report: `Docs/researches/groups/group-002587-522df5b2a47f_research.md`

## `sources/bpf-next/drivers/net/ethernet/micrel/ks8851_common.c`
- Purpose: shared KS8851 logic independent of bus type. It covers chip reset/power mode, MAC initialization, RX filtering, IRQ handling, EEPROM/MII/ethtool support, suspend/resume, MDIO bus registration, and common probe/remove.
- Important symbols/configuration: `ks8851_netdev_ops` wires the generic open/stop/ioctl/xmit/rx-mode/MAC handlers; `ks8851_ethtool_ops` exposes link settings, message level, and EEPROM access. `ks8851_probe_common()` performs power/reset sequencing, validates `KS_CIDER`, caches `KS_CCR`, initializes MAC, registers an MDIO bus, and then registers the netdev. `ks8851_irq()` is a threaded handler that ACKs `KS_ISR`, handles TX space updates, drains RX packets via `ks8851_rx_pkts()`, and reprograms RX filters after `IRQ_RXPSI`.
- Dependencies: bus callbacks from `struct ks8851_net`, MII helpers (`generic_mii_ioctl`, `mii_check_link`, `mii_ethtool_*`), EEPROM 93cx6 helpers, device tree MAC helpers, GPIO/regulator frameworks, and MDIO core.
- Integration role: this file is the transport-neutral control plane. Bus drivers only provide locking and I/O primitives plus transport-specific TX scheduling; everything else funnels through these routines. `ks8851_net_open()`/`ks8851_net_stop()` define the canonical runtime programming sequence used by both SPI and parallel variants.
- Risks: RX path relies on a two-stage filter update: worker disables RXQ, then IRQ `IRQ_RXPSI` commits new hash/filter registers. If interrupts are misconfigured, RX mode changes may stall. `ks8851_phy_read()` intentionally returns `0` on unsupported registers to placate old MII tooling, which hides real errors. Probe error paths disable regulators but do not visibly unregister netdev because registration is later; that sequencing is correct but worth tracing.
- Study notes: read `ks8851_set_rx_mode()` together with `ks8851_rxctrl_work()` and the `IRQ_RXPSI` block in `ks8851_irq()` to understand filter reconfiguration. `ks8851_register_mdiobus()` plus `ks8851_mdio_read()` show how the embedded PHY is surfaced to Linux despite register-layout quirks.
