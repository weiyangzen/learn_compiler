# Research: sources/bpf-next/drivers/net/ethernet/atheros/atlx/atlx.h

Source group: `group-002398-15ef66195ca1`
Grouped report: `Docs/researches/groups/group-002398-15ef66195ca1_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/atlx/atlx.h`
- Purpose: shared Attansic hardware/common definitions header. It centralizes register offsets, PHY constants, WOL bits, advertisement masks, and SPI flash command metadata used across driver variants.
- Important symbols/configuration: major register map starts here (`REG_MASTER_CTRL`, `REG_MDIO_CTRL`, `REG_MAC_CTRL`, `REG_ISR`, `REG_WOL_CTRL`); PHY constants include `MII_ATLX_PSSR_*`, advertisement flags, and wake flags like `ATLX_WUFC_*`; error codes such as `ATLX_ERR_PHY*` are consumed by `atl2.c`.
- Dependencies: pure definition header; included by `atl2.h` and likely other Attansic-family drivers.
- Integration role: acts as the cross-driver ABI/configuration layer for Attansic devices, allowing per-device headers like `atl2.h` to stay smaller and share MDIO/WOL/PCI/register semantics.
- Risks: this is a dense legacy register header with duplicated concepts (`PCI_REG_COMMAND` appears here and in `atl2.h`), broad scope, and several FIXME remnants. Consumers must know which definitions are actually valid for their chip variant.
- Study notes: many register/bit names used by `atl2.c` come from here, especially power-management, WOL, MDIO, and PHY speed/duplex decode. The SPI flash and VPD definitions are also what make the MAC-address recovery path work.
