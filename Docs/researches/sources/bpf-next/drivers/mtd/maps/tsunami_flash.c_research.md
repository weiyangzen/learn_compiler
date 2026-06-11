# Research: sources/bpf-next/drivers/mtd/maps/tsunami_flash.c

Source group: `group-002333-da3e6454fa68`
Grouped report: `Docs/researches/groups/group-002333-da3e6454fa68_research.md`

## `sources/bpf-next/drivers/mtd/maps/tsunami_flash.c`
- Purpose: Alpha Tsunami TIG-bus flash driver with custom byte-oriented accessors.
- Key symbols/config: `tsunami_flash_read8()`/`write8()` and copy helpers route through `tsunami_tig_readb()`/`writeb()`; initialization enables the flash through `FLASH_ENABLE_PORT`, then probes `"cfi_probe"`, `"jedec_probe"`, and `"map_rom"` in sequence.
- Dependencies/integration/risk: tightly coupled to Alpha/Tsunami platform helpers and a maximum size cap `MAX_TIG_FLASH_SIZE`. Study note: the driver deliberately exposes only 8-bit operations and silently bounds copy loops by `MAX_TIG_FLASH_SIZE`; it never disables the flash again on exit.
