# Research: sources/bpf-next/drivers/phy/microchip/lan966x_serdes_regs.h

Source group: `group-002978-c11dc3c4005e`
Grouped report: `Docs/researches/groups/group-002978-c11dc3c4005e_research.md`

## `sources/bpf-next/drivers/phy/microchip/lan966x_serdes_regs.h`
Purpose: register-definition header for LAN966X SerDes/HSIO programming.

Important symbols/configuration:
- `HSIO_SD_CFG`, `HSIO_MPLL_CFG`, `HSIO_SD_STAT`, `HSIO_HW_CFG`, `HSIO_RGMII_CFG`, and `HSIO_DLL_CFG` macros define register addressing via the compact `__REG(...)` encoding.
- Each field provides `*_SET()` and `*_GET()` helpers built on `FIELD_PREP`/`FIELD_GET`.
- `enum lan966x_target` defines `TARGET_HSIO`, matching the address-calculation scheme in the C file.

Dependencies:
- `linux/bitfield.h`, `linux/types.h`, and `linux/bug.h`.

Integration role:
- Supplies the symbolic ABI between the driver and HSIO register layout. The `.c` file’s `lan_offset()`/`lan_rmw()` wrappers decode these composite macros into actual offsets.

Risks:
- The `__REG(...)` encoding is dense; misuse is easy if future maintainers do not preserve the argument order.
- No comments explain the tuple layout beyond usage patterns.

Study notes:
- Understanding `lan_offset_()` in the C file makes this header much easier to read: these macros are not plain offsets, they are structured address descriptors.
