# Research: sources/bpf-next/drivers/net/can/m_can/tcan4x5x-regmap.c

Source group: `group-002357-5457e27aad08`
Grouped report: `Docs/researches/groups/group-002357-5457e27aad08_research.md`

## `sources/bpf-next/drivers/net/can/m_can/tcan4x5x-regmap.c`
Purpose: custom regmap bus implementation for TCAN4x5x SPI framing and access restrictions. Important symbols are SPI instruction encodings, `tcan4x5x_regmap_{gather_write,write,read}()`, the read/write access tables, `tcan4x5x_regmap` config, and `tcan4x5x_bus`; dependencies are SPI controller capabilities, regmap, and the buffer structs from `tcan4x5x.h`. Integration role: hides TCAN’s 24-bit-address-plus-length SPI protocol behind standard regmap APIs used by the TCAN core file. Risks: half-duplex vs full-duplex handling, raw transfer length limits, and endian assumptions are protocol-sensitive. Study note: the access tables are a compact specification of which TCAN and MCAN ranges the driver expects to touch.
