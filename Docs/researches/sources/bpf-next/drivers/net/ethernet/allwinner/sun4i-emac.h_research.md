# Research: sources/bpf-next/drivers/net/ethernet/allwinner/sun4i-emac.h

Source group: `group-002383-4a9fb90dce08`
Grouped report: `Docs/researches/groups/group-002383-4a9fb90dce08_research.md`

## `sources/bpf-next/drivers/net/ethernet/allwinner/sun4i-emac.h`
- Register and bitfield definitions for the Sun4i EMAC controller.
- Important symbols: core control registers (`EMAC_CTL_REG`, RX/TX regs, interrupt bits), RX header decode macros, MAC configuration fields, MII clock settings, and undocumented magic constants used by the driver.
- Dependencies: none beyond preprocessor use in `sun4i-emac.c`.
- Integration role: hardware contract layer for MMIO programming and RX status decoding.
- Risks/study notes: several values are undocumented or minimally explained, notably `EMAC_UNDOCUMENTED_MAGIC`; correctness depends entirely on matching vendor behavior.
