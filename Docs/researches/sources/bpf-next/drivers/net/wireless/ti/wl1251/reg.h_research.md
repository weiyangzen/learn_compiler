# Research: sources/bpf-next/drivers/net/wireless/ti/wl1251/reg.h

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/reg.h`
- Purpose: wl1251 hardware register map, interrupt bit definitions, RX filter presets, chip IDs, firmware-load constants, and rate/modulation encodings.
- Important symbols/config: defines `REGISTERS_BASE`, ELP/EEPROM/control registers, `enum wl12xx_acx_int_reg`, RX config/filter macros, interrupt trigger bits, firmware chunk/header sizes, and rate enums shared by RX/TX parsing.
- Dependencies/integration: consumed across the entire wl1251 stack, especially IO translation, boot, IRQ, RX, TX, and power-save code.
- Risks/study notes: this header mixes several domains: physical addresses, ACX logical indices, RX policy bits, rate tables, and boot constants. Duplicate `EE_*` macros appear later in the file for compatibility naming; understanding which identifiers are raw addresses vs logical enum slots matters.
