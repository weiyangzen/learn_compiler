# Research: sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-common.h

Source group: `group-002388-0b655c36c64b`
Grouped report: `Docs/researches/groups/group-002388-0b655c36c64b_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-common.h`
- Purpose: central hardware definition header for the AMD XGBE driver. It declares register offsets, bitfield layouts, constant values, MDIO/vendor register numbers, descriptor field encodings, and the MMIO/MDIO accessor macros used across the driver.
- Important symbols/config:
  - Register spaces: DMA (`DMA_*`), MAC (`MAC_*`), MMC, MTL, PCS/XPCS, SerDes (`SIR*`, `RXTX_*`), MAC-control/XP, I2C.
  - Descriptor layouts: `RX_NORMAL_DESC*`, `TX_NORMAL_DESC*`, `TX_CONTEXT_DESC*`, plus packet-attribute/error bitfields used by software state.
  - Generic bitfield helpers: `GET_BITS`, `SET_BITS`, little-endian variants, and typed wrappers such as `XGMAC_IOREAD_BITS`, `XGMAC_DMA_IOWRITE_BITS`, `XMDIO_READ/WRITE`.
- Dependencies:
  - Linux MMIO/endianness primitives such as `ioread32`, `iowrite32`, `le32_to_cpu`, `cpu_to_le32`, `BIT`.
  - Driver-private objects with mapped register bases and callbacks: `_pdata->xgmac_regs`, `xpcs_regs`, `xprop_regs`, `xi2c_regs`, `sir*`, `rxtx_regs`, and `hw_if.read_mmd_regs/write_mmd_regs`.
- Integration role: this is the ABI contract between the driver and the MAC/DMA/PCS hardware. All later `.c` files are written in terms of these symbolic fields instead of raw literals.
- Risks:
  - Macro-heavy interface is not type-safe; incorrect prefix/field pairing silently produces wrong register programming.
  - `SET_BITS`-style masks use `0x1 << width`; safe for current narrow fields, but would be undefined for full-width fields.
  - Accessors perform read-modify-write without implicit locking; callers must provide serialization where needed.
- Study notes:
  - Learn the naming pattern: `<REG>_<FIELD>_{INDEX,WIDTH}` feeds the `XGMAC_*BITS` macros.
  - The header also documents hardware-generation differences, especially PCS windowing and MDIO/vendor registers.
