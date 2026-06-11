# Research: sources/bpf-next/drivers/net/ethernet/jme.c

Source group: `group-002526-6b3da66588ae`
Grouped report: `Docs/researches/groups/group-002526-6b3da66588ae_research.md`

## `sources/bpf-next/drivers/net/ethernet/jme.c`
- Purpose: main Linux PCI driver implementation for JMicron JMC250/JMC260 Ethernet MAC/PHY, covering probe/remove, PHY/MDIO control, DMA ring management, TX/RX paths, interrupts, NAPI/tasklets, power management, ethtool, EEPROM, WoL, and pseudo hot-plug logic.
- Important symbols/configuration:
  - Module params `force_pseudohp`, `no_pseudohp`, `no_extplug` alter aggressive power / pseudo hot-plug behavior.
  - Core lifecycle: `jme_init_one()`, `jme_open()`, `jme_close()`, `jme_remove_one()`, `jme_suspend()`, `jme_resume()`, `jme_shutdown()`.
  - PHY/MDIO: `jme_mdio_read()`, `jme_mdio_write()`, `jme_reset_phy_processor()`, `jme_phy_calibration()`, `jme_phy_setEA()`, `jme_restart_an()`.
  - MAC/rings: `jme_setup_{tx,rx}_resources()`, `jme_enable_{tx,rx}_engine()`, `jme_disable_{tx,rx}_engine()`, `jme_start_xmit()`, `jme_process_receive()`, `jme_tx_clean_tasklet()`.
  - Interrupt/polling: `jme_intr_msi()`, `jme_intr()`, `jme_msi()`, `jme_poll()`, PCC helpers (`jme_dynamic_pcc()`, `jme_start_pcc_timer()`).
  - Ethtool hooks exposed through `jme_ethtool_ops`; netdev entry points via `jme_netdev_ops`.
- Dependencies:
  - Linux PCI, netdev, ethtool, MII/PHY, DMA mapping, NAPI, tasklets, workqueues, PM.
  - Register/bit definitions and adapter layout come from `jme.h`.
- Integration role:
  - Binds to PCI IDs `JMC250`/`JMC260`, ioremaps BAR0, registers a netdevice, then coordinates PCI config space, MMIO MAC blocks, internal PHY, and DMA rings.
  - Uses NAPI conditionally with a polling flag; otherwise RX/TX cleaning happens in tasklets.
- Risks:
  - Heavy concurrency surface: mixed tasklets, workqueue, atomics, NAPI, and IRQ paths around `link_changing`, `rx_cleaning`, `tx_cleaning`, and `rx_empty`.
  - Error handling in TX path is fragile: `jme_fill_tx_desc()` failure after `jme_alloc_txdesc()` consumes ring space but `jme_start_xmit()` still returns `NETDEV_TX_OK`.
  - Busy-wait loops (`udelay`, `mdelay`, polling MMIO/MDIO) can stall on broken hardware.
  - Several chip-revision workarounds and power-state branches imply hardware-specific behavior is hard to reason about without datasheet validation.
- Study notes:
  - Read with `jme.h` side-by-side; most logic is register programming.
  - Track the link-change flow: IRQ -> `linkch_task` -> stop engines/free rings -> `jme_check_link()` -> reallocate/restart.
  - TX descriptor usage is two-plus-fragments: one control/header descriptor plus mapped head and frag descriptors.
