# Research: sources/bpf-next/drivers/mtd/maps/physmap-ixp4xx.c

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/maps/physmap-ixp4xx.c`
- IXP4xx-specific physmap add-on for little-endian address/data swizzling on the expansion bus. Core logic is in `flash_read16()/flash_write16()`, `ixp4xx_read16()`, and the custom `ixp4xx_copy_from()` byte reconstruction path.
- It depends on the generic physmap core to supply the resource and to call `of_flash_probe_ixp4xx()` for `"intel,ixp4xx-flash"`. Study note: this file is specifically about command/data lane correction; it installs `read`/`write`/`copy_from` but intentionally leaves `copy_to` unset.
