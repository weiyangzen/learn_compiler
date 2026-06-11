# Research: sources/bpf-next/drivers/net/ethernet/dlink/dl2k.h

Source group: `group-002445-99b2d084d476`
Grouped report: `Docs/researches/groups/group-002445-99b2d084d476_research.md`

## `sources/bpf-next/drivers/net/ethernet/dlink/dl2k.h`
- Purpose: shared hardware/driver definitions for `dl2k.c`.
- Important symbols/config:
  - Ring sizing and MTU constants: `TX_RING_SIZE`, `RX_RING_SIZE`, `PACKET_SIZE`, `MAX_JUMBO`, `TX_TIMEOUT`.
  - Register map enums: `dl2x_offsets`.
  - Bitfields: `IntStatus_bits`, `ReceiveMode_bits`, `MACCtrl_bits`, `TFC_bits`, `RFS_bits`, reset and LED bits.
  - EEPROM layout: `SROM_t`.
  - Descriptor and private state: `struct netdev_desc`, `struct netdev_private`.
  - PCI IDs: `rio_pci_tbl`, `CHIP_IP1000A`.
- Dependencies: Linux core headers plus PCI/net/MII/ethtool/DMA-adjacent types; exports `MODULE_DEVICE_TABLE`.
- Integration role: defines the ABI between the driver and hardware registers/descriptors, plus all per-device software state used across probe/open/IRQ/PM paths.
- Risks:
  - `struct netdev_desc` encodes DMA address and length into `fraginfo`; callers must preserve upper/lower bit semantics exactly.
  - Large `struct netdev_private` contains many mutable fields touched from timer, IRQ, and TX contexts, so lock discipline matters.
  - `mcast_filter[4]` exists in private state but the visible driver mostly computes multicast tables on stack, so this field may be vestigial.
- Study notes: understand the split between low-word vs high-word MAC/ASIC control bits and the use of 48-bit DMA address extraction via `DMA_BIT_MASK(48)`.
