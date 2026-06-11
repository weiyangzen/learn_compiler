# Research: sources/bpf-next/drivers/net/ethernet/atheros/atl1e/atl1e_hw.h

Source group: `group-002397-b6a868f6a643`
Grouped report: `Docs/researches/groups/group-002397-b6a868f6a643_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/atl1e/atl1e_hw.h`
- Purpose: hardware contract for the `atl1e` PCIe NIC driver. It exposes low-level helper prototypes and a large register/bitfield map for MAC, PHY, DMA, RSS, WoL, EEPROM/SPI/TWSI, interrupt, and descriptor programming.
- Important symbols:
  - Hardware entry points: `atl1e_reset_hw`, `atl1e_init_hw`, `atl1e_read_mac_addr`, `atl1e_read/write_phy_reg`, `atl1e_phy_*`, `atl1e_read/write_eeprom`, `atl1e_restart_autoneg`.
  - Core register families: `REG_MASTER_CTRL`, `REG_MAC_CTRL`, `REG_MDIO_CTRL`, `REG_RXQ_CTRL`, `REG_TXQ_CTRL`, `REG_DMA_CTRL`, `REG_ISR/REG_IMR`, descriptor base/load registers, WoL registers, RSS registers.
  - PHY/MII definitions: `MII_AT001_*`, `MII_INT_*`, status/control bits used by link negotiation code.
- Dependencies: only kernel type/MII headers here, but semantically coupled to `struct atl1e_hw` / `struct atl1e_adapter` definitions in `atl1e.h` and to all MMIO access macros used by the `.c` files.
- Integration role: this header is the ABI between driver logic and device registers; `atl1e_main.c` programs rings, interrupts, link state, checksum/RSS/WoL behavior entirely through these constants.
- Risks:
  - One suspicious empty macro line: `#define     TWSI_CTRL_SMB_SLV_ADDR` has no value; consumers must avoid it or compilation/logic will be wrong.
  - Many bitfields are encoded manually; driver correctness depends on exact shifts/masks matching silicon.
  - The register set mixes PCI config-space style offsets and MMIO offsets; misuse would be easy without careful caller discipline.
- Study notes:
  - Read this as a hardware map first: reset/PCIe/flash at low offsets, MAC/PHY control around `0x1400+`, queue/DMA around `0x1580+`, interrupts around `0x1600+`.
  - `GPHY_CTRL_DEFAULT` and `GPHY_CTRL_PW_WOL_DIS` are useful summaries of normal vs power-save PHY states.
  - `IMR_NORMAL_MASK`, `ISR_TX_EVENT`, and `ISR_RX_EVENT` define the driver’s default interrupt policy.
