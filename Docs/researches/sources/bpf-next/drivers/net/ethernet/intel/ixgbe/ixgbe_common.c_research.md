# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_common.c

Source group: `group-002519-392f030aeeff`
Grouped report: `Docs/researches/groups/group-002519-392f030aeeff_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_common.c`
- Purpose: shared ixgbe MAC/PHY/NVM support layer. It centralizes generic hardware bring-up, flow control, EEPROM/NVM access, address/VLAN/multicast programming, manageability commands, PCIe shutdown handling, thermal sensor reads, and link-speed helpers used across multiple MAC generations.
- Important symbols/configuration: `ixgbe_setup_fc_generic`, `ixgbe_fc_enable_generic`, `ixgbe_fc_autoneg*`, `ixgbe_start_hw_generic`, `ixgbe_init_hw_generic`, `ixgbe_stop_adapter_generic`, EEPROM paths (`ixgbe_*eeprom*`, `ixgbe_*eerd*`, `ixgbe_*eewr*`), SW/FW semaphores (`ixgbe_acquire_swfw_sync`, `ixgbe_release_swfw_sync`), address/VLAN tables (`ixgbe_set_rar_generic`, `ixgbe_set_vfta_generic`, `ixgbe_update_mc_addr_list_generic`), host interface commands (`ixgbe_host_interface_command`, `ixgbe_hic_unlocked`), multispeed fiber helpers, and the MAC-dependent constant table `ixgbe_mvals_8259X`.
- Dependencies: heavy use of `struct ixgbe_hw` ops tables (`hw->mac.ops`, `hw->phy.ops`, `hw->eeprom.ops`), register access macros from `ixgbe_common.h`, MDIO/I2C constants, PCI config helpers, Linux sleeps/delays, and netdev logging macros.
- Integration role: this is the core reusable implementation behind per-device frontends. Higher-level driver code can swap behavior through ops hooks while reusing the same generic register/NVM/link logic.
- Risks: many routines directly manipulate hardware state and depend on precise ordering, flushes, and delays; semaphore misuse can deadlock EEPROM/FW access; EEPROM page-size detection overwrites a scratch region by design; `ixgbe_set_vfta_generic` has subtle VT/VLVF/VLVFB consistency rules; link handling mixes device- and media-specific branches, so extending device IDs incorrectly can silently break FC autoneg or speed decoding.
- Study notes: trace the lifecycle through `reset_hw -> start_hw -> setup_fc -> init_rx_addrs`; group the file mentally into subsystems: flow control, EEPROM/NVM, address filters, PCIe reset/shutdown, manageability, thermals, and link helpers. The ops-table indirection is the key abstraction boundary.
