# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/debugfs.c

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/debugfs.c`
- Purpose: debugfs surface for live register access and internal statistics/eeprom dumps.
- Important symbols/integration: `fops_regval`, `mt7601u_ampdu_stat_show`, `mt7601u_eeprom_param_show`, and `mt7601u_init_debugfs`; depends on `dev->stats`, EEPROM structures, and generic register helpers. Risks/study notes: raw register write access is powerful and unsafe by design; stats formatting reveals expected internal counter layout.
