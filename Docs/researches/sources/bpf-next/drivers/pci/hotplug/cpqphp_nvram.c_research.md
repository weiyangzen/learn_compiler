# Research: sources/bpf-next/drivers/pci/hotplug/cpqphp_nvram.c

Source group: `group-002955-9f6c1f573320`
Grouped report: `Docs/researches/groups/group-002955-9f6c1f573320_research.md`

## `sources/bpf-next/drivers/pci/hotplug/cpqphp_nvram.c`
- Purpose: optional Compaq NVRAM/ROM integration for persisting and restoring hotplug resource availability via BIOS Int15 environment-variable services.
- Important symbols: ROM offsets `ROM_INT15_PHY_ADDR`, EV ops `READ_EV` / `WRITE_EV`; static `evbuffer`; serialized formats `ev_hrt_header` and `ev_hrt_ctrl`; exported `compaq_nvram_init/load/store`.
- Integration role: on load, reconstructs controller resource lists from firmware-stored records; on unload/store, serializes controller resource pools back to the `CQTHPS` environment variable after invalidating old data.
- Dependencies: Compaq ROM signature check, inline assembly BIOS call `access_EV()`, global controller list, and resource list helpers from cpqphp.
- Risks: architecture- and firmware-specific inline asm and real-mode BIOS conventions; fixed 1024-byte buffer; lots of pointer walking with bounds checks but still tight coupling to opaque firmware format.
- Study notes: this file is only relevant when `CONFIG_HOTPLUG_PCI_COMPAQ_NVRAM` is enabled. It is a persistence side channel, not the live hotplug path.
