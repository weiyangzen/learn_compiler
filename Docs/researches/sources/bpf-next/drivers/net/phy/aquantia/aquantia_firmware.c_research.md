# Research: sources/bpf-next/drivers/net/phy/aquantia/aquantia_firmware.c

Source group: `group-002692-70331273f5bb`
Grouped report: `Docs/researches/groups/group-002692-70331273f5bb_research.md`

## `sources/bpf-next/drivers/net/phy/aquantia/aquantia_firmware.c`
- Purpose: loads Aquantia firmware either from an NVMEM cell named `firmware` or from a filesystem blob named by `firmware-name`, validates it, writes DRAM/IRAM through the PHY mailbox, and releases the on-chip microcontroller.
- Important symbols: `aqr_fw_header`, `aqr_fw_validate_get()` bounds checks, endian helpers for BE16/LE16/LE24 parsing, `aqr_fw_load_memory()` with rolling CRC-ITU validation, and `aqr_fw_boot()` which interprets primary/header offsets.
- Dependencies/integration: called from `aqr107_probe()` before normal configuration. It depends on `crc-itu-t`, `firmware`, `nvmem`, unaligned access helpers, and shared mailbox register definitions from `aquantia.h`.
- Risks/study notes: this is one of the more defensive loaders in the set; it validates offsets and alignment before touching hardware. Error handling around individual `phy_write_mmd()` calls is lighter than the structural validation, so bus write failures may surface later than ideal.
