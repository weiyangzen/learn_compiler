# Research: sources/bpf-next/drivers/net/dsa/microchip/lan937x_reg.h

Source group: `group-002369-0498a7fdb3b4`
Grouped report: `Docs/researches/groups/group-002369-0498a7fdb3b4_research.md`

## `sources/bpf-next/drivers/net/dsa/microchip/lan937x_reg.h`
- Purpose: register/bitfield map for LAN937x switches, including global control, interrupt, VLAN/LUE, VPHY indirect access, per-port MAC/xMII/classification/shaping, and RGMII timing constants.
- Important symbols: `PORT_CTRL_ADDR()` encodes port-scoped register addresses; `REG_SW_CFG_STRAP_VAL` plus `SW_CASCADE_ID_CFG` / `SW_VPHY_ADD_CFG` feed PHY address remapping; `REG_VPHY_IND_{ADDR,DATA,CTRL}__2` and `VPHY_IND_*` drive indirect PHY transactions; `REG_PORT_XMII_CTRL_{4,5}` plus `PORT_TUNE_ADJ` / `PORT_DLL_RESET` support RGMII delay tuning.
- Dependencies: consumed by `lan937x_main.c` and any other LAN937x-family implementation files; uses standard kernel bitfield helpers like `BIT`, `GENMASK`, `FIELD_PREP`.
- Integration role: hardware ABI surface for the driver. The constants encode lane/port numbering differences, interrupt masks, and timing codes used during setup and phylink configuration.
- Risks: correctness is tightly coupled to datasheet numbering, especially `LAN937X_RGMII_{1,2}_PORT` and delay constants; `FR_MIN_SIZE` is a hard-coded jumbo threshold surrogate; header-only bit definitions make silent misuse easy.
- Study notes: group definitions by functional block rather than numeric order: global control, VPHY access, port MAC/xMII, then RGMII timing. That makes matching the header to `lan937x_main.c` much easier.
