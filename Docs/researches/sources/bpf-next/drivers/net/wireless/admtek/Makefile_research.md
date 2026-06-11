# Research: sources/bpf-next/drivers/net/wireless/admtek/Makefile

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireless/admtek/Makefile`
Purpose: compile `adm8211.o` when `CONFIG_ADM8211` is set. Integration role: direct build hook from admtek Kconfig.
Study notes: no extra composition or helper objects; all logic lives in one large C file.
