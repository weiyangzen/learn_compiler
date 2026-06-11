# Research: sources/bpf-next/include/linux/mdio/mdio-i2c.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/mdio/mdio-i2c.h`
Defines the MDIO-over-I2C bridge interface. The only substantial symbols are `enum mdio_i2c_proto` and `mdio_i2c_alloc()` for creating an `mii_bus` backed by an `i2c_adapter`.
It integrates adapter-specific management protocols such as `MDIO_I2C_MARVELL_C22`, `MDIO_I2C_C45`, and `MDIO_I2C_ROLLBALL`. Risk is protocol mismatch: callers must choose the right bridge flavor because the header provides no runtime negotiation.
