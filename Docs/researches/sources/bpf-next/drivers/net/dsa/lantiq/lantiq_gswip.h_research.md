# Research: sources/bpf-next/drivers/net/dsa/lantiq/lantiq_gswip.h

Source group: `group-002366-c80d3bd41f47`
Grouped report: `Docs/researches/groups/group-002366-c80d3bd41f47_research.md`

## `sources/bpf-next/drivers/net/dsa/lantiq/lantiq_gswip.h`
- Purpose: primary register and type definition header for GSWIP common/front-end drivers.
- Important symbols:
  - Extensive register/bitfield definitions for MDIO controller, MII blocks, core switch, PCE tables, MAC control, DMA port control.
  - `GSWIP_VERSION_GE()` compensates for hardware’s reversed major/minor byte ordering.
  - `GSWIP_MAX_PACKET_LENGTH` documents a practical RX limit of 2400 bytes due to observed lockups/drops.
  - Core structs: `gswip_pce_microcode`, `gswip_hw_info`, `gswip_gphy_fw`, `gswip_vlan`, `gswip_priv`.
- Dependencies/integration:
  - Shared by `lantiq_gswip.c`, `lantiq_gswip_common.c`, and MaxLinear GSW1xx files.
  - `gswip_hw_info` is the abstraction point for hardware-family differences: max ports, allowed CPU ports, MII register presence, PCE microcode, phylink/PCS hooks.
- Risks:
  - Many register defines encode hardware quirks directly; misuse across families is easy without respecting `hw_info`.
  - The MTU comment is operationally গুরুত্বপূর্ণ: software may advertise a higher theoretical capability than this header endorses as safe.
- Study notes:
  - Read this before the common driver; it explains why the common code branches on `hw_info` rather than separate subclasses.
