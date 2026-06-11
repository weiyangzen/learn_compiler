# Research: sources/bpf-next/drivers/media/pci/cobalt/cobalt-flash.c

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-flash.c`
- Purpose: expose onboard NOR flash through Linux MTD using the BAR1 bus bridge.
- Important symbols: static `cobalt_flash_map`; `flash_read16()`, `flash_write16()`, `flash_copy_from()`, `flash_copy_to()` implement map operations; `cobalt_flash_probe()` attaches via `cfi_probe`; `cobalt_flash_remove()` unregisters and destroys the map.
- Dependencies: MTD map/CFI layer and `cobalt_bus_*` helpers.
- Integration role: optional board-management path giving kernel access to onboard flash memory.
- Risks: `cobalt_flash_map` is file-static/global, so multiple cards would share mutable map state; `flash_copy_to()` logs every write; no partitioning is described.
- Study notes: the flash is viewed through the same indirect bus window as CPLD access, not direct PCI memory.
