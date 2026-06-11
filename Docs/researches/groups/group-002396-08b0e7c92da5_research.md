## `sources/bpf-next/drivers/net/ethernet/atheros/alx/reg.h`
Purpose: pure register/bitfield map for the `alx` PCIe Ethernet MAC/PHY family (`AR8161/62`, `AR8171/72`, `E2200/2400/2500`), covering PCI config, MAC/DMA, RSS/MSI-X, WoL, MIB counters, and PHY debug/extended MDIO space.
Important symbols/configuration: device IDs and revision encoding (`ALX_PCI_REVID_SHIFT`, `ALX_REV_*`), core control blocks (`ALX_MASTER`, `ALX_PMCTRL`, `ALX_MAC_CTRL`, `ALX_DMA`, `ALX_ISR/IMR`), ring/register addresses, WoL pattern tables, and PHY/MIIDBG constants. Dependency is the kernel `BIT()` macro and consumers in the `alx` driver; study it as a hardware ABI, with care around revision-gated comments (“for B0”, “for C0+”) because wrong macro selection would program incompatible silicon state.

## `sources/bpf-next/drivers/net/ethernet/atheros/atl1c/Makefile`
Purpose: Kbuild aggregation for the `atl1c` driver object.
Important symbols/configuration: `obj-$(CONFIG_ATL1C)` controls build inclusion; final `atl1c.o` is linked from `atl1c_main.o`, `atl1c_hw.o`, and `atl1c_ethtool.o`. Integration role is minimal but it defines the compilation boundary for the visible driver subset.

## `sources/bpf-next/drivers/net/ethernet/atheros/atl1c/atl1c.h`
Purpose: main shared driver header for `atl1c`, defining descriptor layouts, software ring/buffer structures, adapter/hardware state, wake/VLAN helpers, and MMIO access macros.
Important symbols/configuration: TPD/RRS bit layouts, `struct atl1c_hw`, ring structs, `struct atl1c_adapter`, queue limits, buffer flag state machine, and register access wrappers like `AT_READ_REG`. Dependencies are Linux net/pci/skbuff/NAPI APIs plus `atl1c_hw.h`; study notes: this header is the contract between `main`, `hw`, and `ethtool`, and the hibernate-aware read macros intentionally double-read registers, which is subtle hardware-facing behavior.

## `sources/bpf-next/drivers/net/ethernet/atheros/atl1c/atl1c_ethtool.c`
Purpose: ethtool control surface for link settings, register dumps, EEPROM access, WoL, and message level.
Important symbols/configuration: `atl1c_get/set_link_ksettings`, `atl1c_get_regs`, `atl1c_get/set_wol`, and the `atl1c_ethtool_ops` table. Integration depends on PHY/EEPROM helpers from `atl1c_hw.c` and state in `atl1c_adapter`; visible risks are a likely off-by-one in EEPROM reads (`for (i = first_dword; i < last_dword; i++)` but later copies through `last_dword`), unreachable `return 0`, and WoL getters exposing unicast/multicast/broadcast state that setters reject.

## `sources/bpf-next/drivers/net/ethernet/atheros/atl1c/atl1c_hw.c`
Purpose: low-level hardware helpers for EEPROM/MAC address handling, MDIO/PHY access, autonegotiation, power saving, and post-link PHY tuning.
Important symbols/configuration: EEPROM presence/load paths, `atl1c_read/write_phy_core`, PHY debug/ext accessors, `atl1c_phy_reset/init`, `atl1c_power_saving`, and `atl1c_post_phy_linkchg`; many paths branch on `nic_type` and `hibernate`.
Integration role: this is the hardware-abstraction layer used by `atl1c_main.c` and `atl1c_ethtool.c`. Risks/study notes: EEPROM-exists semantics differ from `atl1e`; many descriptor/register fields are parsed without endian conversion on `__le32`, which is little-endian friendly but portability-sensitive; PHY setup is heavily silicon-revision specific.

## `sources/bpf-next/drivers/net/ethernet/atheros/atl1c/atl1c_hw.h`
Purpose: register map and helper macros for `atl1c` hardware, including PCIe/MAC/DMA/PHY/MDIO definitions and exported low-level function prototypes.
Important symbols/configuration: `FIELD_GETX/SETX/FIELDX`, PCI IDs/revisions, MMIO register offsets, interrupt masks, DMA/RX/TX configuration fields, WoL bits, and MIIDBG/MIIEXT constants. Integration role is foundational: every `atl1c` source file consumes these hardware ABI constants; study it alongside `atl1c_hw.c` to connect register programming with behavior.

## `sources/bpf-next/drivers/net/ethernet/atheros/atl1c/atl1c_main.c`
Purpose: full PCI/netdev driver: probe/remove, reset/init, ring allocation, NAPI RX/TX paths, interrupt handling, suspend/resume, multicast/VLAN/MTU, and transmit mapping/offloads.
Important symbols/configuration: PCI ID table, queue register map `atl1c_qregs`, `atl1c_probe/open/close/up/down`, ring setup/configure routines, `atl1c_intr`, `atl1c_clean_rx/tx`, and TSO/checksum/DMA mapping helpers. Dependencies span the entire kernel netdev stack plus `atl1c_hw.c` helpers.
Risks/study notes: this file contains several visible sharp edges: `atl1c_alloc_queues()` is a stub, `atl1c_init_ring_ptrs()` appears to index `buffer_info[i]` inside a `j` loop, descriptor parsing often ignores little-endian annotations, multi-RFD RX is explicitly unsupported, and `atl1c_open()` unconditionally calls `atl1c_free_irq()` on error even if IRQ setup never succeeded.

## `sources/bpf-next/drivers/net/ethernet/atheros/atl1e/Makefile`
Purpose: Kbuild linkage for the older `atl1e` driver.
Important symbols/configuration: `CONFIG_ATL1E` selects build; `atl1e.o` links `atl1e_main.o`, `atl1e_hw.o`, `atl1e_ethtool.o`, and `atl1e_param.o`. Integration note: unlike `atl1c`, this build includes a separate parameter module, indicating runtime tunables exist outside the visible subset.

## `sources/bpf-next/drivers/net/ethernet/atheros/atl1e/atl1e.h`
Purpose: shared header for `atl1e`, defining descriptors, RX page model, adapter/hardware state, wake/error codes, and MMIO helpers.
Important symbols/configuration: `struct atl1e_tpd_desc`, `struct atl1e_recv_ret_status`, TX/RX ring/page descriptors, `struct atl1e_hw`, and feature/advertisement constants. Dependencies mirror `atl1c` but with a different RX architecture (page-based rather than separate RFD/RRD rings).
Risks/study notes: `AT_TPD_TAG_TO_VLAN_TAG` visibly references `_tdp` instead of `_tpd`, suggesting a typo; `AT_READ_REG` here returns a value directly, unlike the hibernate-aware `atl1c` macro set, so cross-driver assumptions do not transfer cleanly.

## `sources/bpf-next/drivers/net/ethernet/atheros/atl1e/atl1e_ethtool.c`
Purpose: ethtool support for `atl1e`, including link settings, register/EEPROM access, WoL, and driver info.
Important symbols/configuration: `atl1e_get/set_link_ksettings`, `atl1e_get/set_eeprom`, and `atl1e_ethtool_ops`. Integration depends on PHY/EEPROM helpers from `atl1e_hw.c` and driver state in `atl1e.h`.
Risks/study notes: EEPROM read loop has the same likely off-by-one pattern as `atl1c`; `set_wol` rejects multicast/broadcast/unicast despite getter decoding them; and link-setting code mixes ethtool advertising state with driver-local `ADVERTISE_*` masks, which is easy to misread and worth checking against the missing `atl1e_main.c`.

## `sources/bpf-next/drivers/net/ethernet/atheros/atl1e/atl1e_hw.c`
Purpose: low-level hardware routines for `atl1e`: EEPROM/VPD access, MAC address loading, MDIO PHY access, PCIe init, autoneg advertisement, PHY reset/init, and device reset/init.
Important symbols/configuration: reversed EEPROM existence semantics (`0` means present), `atl1e_read/write_phy_reg`, `atl1e_phy_setup_autoneg_adv`, `atl1e_phy_commit/init`, `atl1e_reset_hw`, and `atl1e_init_hw`. Integration role is the hardware backend used by the unshown `atl1e_main.c` and the visible ethtool hooks.
Risks/study notes: `atl1e_write_eeprom()` is a stub that always returns success, so `ethtool -E` appears nonfunctional in this subset; PHY init is patch-heavy and literal-value driven; and reset/MDIO flows are timeout-based with limited recovery beyond logging.
