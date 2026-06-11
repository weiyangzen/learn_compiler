# Research: sources/bpf-next/arch/mips/sgi-ip22/ip22-nvram.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip22/ip22-nvram.c`
- Purpose: low-level NVRAM/EEPROM read support for IP22 systems.
- Key symbols: serial EEPROM opcodes/bits, `eeprom_cs_on/off`, `eeprom_cmd()`, exported `ip22_eeprom_read()`, exported `ip22_nvram_read()`.
- Dependencies/integration: bit-bangs the EEPROM through `hpc3c0->eeprom` on FullHouse, or reads BBRAM bytes on Guiness. Other platform code uses this for MAC-address discovery.
- Risks/study notes: it relies on delay loops and raw register twiddling with no locking, so concurrent access would be problematic. The EEPROM path is intentionally early/standalone.
