# Research: sources/bpf-next/include/linux/platform_data/mv88e6xxx.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/mv88e6xxx.h`
Purpose: Marvell DSA switch platform data. Key symbols: `struct dsa_mv88e6xxx_pdata` with first-member `dsa_chip_data`, `compatible`, `enabled_ports`, `netdev`, `eeprom_len`, `irq`. Integration role is legacy switch instantiation and CPU/netdev association. Risks/study: first-member layout is relied on by `dsa_register_switch()`.
