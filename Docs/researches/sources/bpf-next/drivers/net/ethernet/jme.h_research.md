# Research: sources/bpf-next/drivers/net/ethernet/jme.h

Source group: `group-002526-6b3da66588ae`
Grouped report: `Docs/researches/groups/group-002526-6b3da66588ae_research.md`

## `sources/bpf-next/drivers/net/ethernet/jme.h`
- Purpose: hardware contract/header for the JME driver: register map, descriptor formats, driver constants, adapter state, helper inlines, and small hardware-specific predicates.
- Important symbols/configuration:
  - Driver IDs/version: `DRV_NAME`, `DRV_VERSION`, PCI device IDs.
  - Descriptor structs: `struct txdesc`, `struct rxdesc`, `struct jme_buffer_info`, `struct jme_ring`.
  - Per-device state: `struct jme_adapter`.
  - Register ranges and offsets: `enum jme_iomap_regs`, `JME_MAC/JME_PHY/JME_MISC/JME_RSS`.
  - Bitfields for TX/RX engines, interrupts, PHY link state, PM, SMB/EEPROM, PCC, APMC.
  - MMIO helpers: `jread32()`, `jwrite32()`, `jwrite32f()`.
  - Inline compatibility/workaround selectors: `is_buggy250()`, `new_phy_power_ctrl()`.
- Dependencies:
  - Linux interrupt/NAPI/netdev/MII types; all runtime behavior is consumed by `jme.c`.
- Integration role:
  - Encodes the ABI between software and device: descriptor ownership bits, completion bits, DMA alignment, register semantics, IRQ masks, and private PCI config registers.
  - Also hides some kernel-version abstractions via NAPI macros.
- Risks:
  - Many numeric register values and private PCI offsets are opaque; maintenance depends on preserving exact bit usage.
  - `RXWBFLAG_MF` and `RXWBFLAG_64BIT` both map to `0x2000`, which is intentional only if descriptor context differs; easy to misuse.
  - `jwrite32()` reads back for debug only under `REG_DEBUG`; normal ordering relies on callers using barriers correctly.
- Study notes:
  - Start from `struct jme_adapter`, then `enum jme_iomap_regs`, then descriptor definitions.
  - The header reveals which features are truly hardware-supported: checksum offload, TSO, VLAN tagging, wake patterns, adaptive interrupt coalescing.
