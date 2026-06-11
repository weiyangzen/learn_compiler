# Research: sources/bpf-next/drivers/thunderbolt/eeprom.c

Source group: `group-003369-61f6cca99af7`
Grouped report: `Docs/researches/groups/group-003369-61f6cca99af7_research.md`

## `sources/bpf-next/drivers/thunderbolt/eeprom.c`
- Purpose: implements legacy EEPROM/DROM access and parsing for Thunderbolt routers, including bit-banged EEPROM reads and DROM entry parsing.
- Important symbols/config:
  - `tb_eeprom_active()`, `tb_eeprom_transfer()`, `tb_eeprom_out()`, `tb_eeprom_in()` bit-bang the EEPROM control register interface.
  - `tb_eeprom_get_drom_offset()` reads DROM location from plug-events capability.
  - DROM layout structures: `tb_drom_header`, `tb_drom_entry_header`, generic/port/USB4 descriptor entry structs.
  - Read paths:
    - Host router: EFI property (`tb_drom_copy_efi()`), DMA/NVM (`tb_drom_copy_nvm()`), or USB4 proxy (`usb4_copy_drom()`).
    - Device router: bit-bang (`tb_drom_bit_bang()`) or USB4 proxy.
  - Parse paths: `tb_drom_parse_v1()`, `usb4_drom_parse()`, `tb_drom_parse_entries()`, plus generic/port entry handlers.
- Dependencies: switch config read/write helpers, `dma_port_flash_read()`, USB4 DROM helpers (`usb4_switch_drom_read`, `usb4_switch_read_uid`), CRC32C and custom CRC8, debugfs DROM blob support.
- Integration role: populates switch identity/metadata (`uid`, vendor/device IDs, vendor/device names, port linkage info) used by topology, policy, and user-visible state.
- Risks:
  - `tb_eeprom_read_n()` returns early on per-byte read failure without obviously disabling EEPROM access; the comment warns active mode must be disabled after use.
  - UID is read via unaligned cast `*(u64 *)(data + 1)`.
  - CRC32 mismatches are warnings, not hard failures; topology metadata may still be accepted from suspect DROMs.
- Study notes: this file mixes transport, caching, and parsing. Split study into “how bytes are fetched” and “how DROM entries mutate `tb_switch`”.
