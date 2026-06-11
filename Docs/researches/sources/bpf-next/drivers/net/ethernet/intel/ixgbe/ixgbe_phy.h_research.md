# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_phy.h

Source group: `group-002522-a61b001cc953`
Grouped report: `Docs/researches/groups/group-002522-a61b001cc953_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_phy.h`
- Purpose: PHY/I2C header exporting EEPROM offsets, SFP/QSFP capability masks, vendor OUIs, timing constants, and prototypes for PHY and module-management routines.
- Important symbols: I2C device addresses `IXGBE_I2C_EEPROM_DEV_ADDR{,2}`; SFF offsets like `IXGBE_SFF_IDENTIFIER`, `IXGBE_SFF_QSFP_*`; cable/type masks (`IXGBE_SFF_DA_*`, `IXGBE_SFF_10GBASE*`, etc.); vendor OUIs; I2C timing constants; function prototypes for MDIO, I2C, module detection, and link setup.
- Dependencies/config: includes `ixgbe_type.h`; the prototypes match implementations in `ixgbe_phy.c`.
- Integration role: central constant map for interpreting optical module EEPROM contents and for driving PHY/I2C operations from the rest of the driver.
- Risks: many offsets and masks are protocol-spec-specific; misuse causes silent misidentification rather than compile errors. Timing constants are embedded policy for bit-banged I2C.
- Study notes: treat this as the reference sheet for `ixgbe_phy.c`; the SFF/QSFP offsets and capability bits explain most of the long module-identification branches there.
