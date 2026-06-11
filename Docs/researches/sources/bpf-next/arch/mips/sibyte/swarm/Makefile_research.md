# Research: sources/bpf-next/arch/mips/sibyte/swarm/Makefile

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/sibyte/swarm/Makefile`
- Purpose/integration: builds SWARM/LittleSur platform files: core setup/platform glue plus two legacy RTC implementations, with `swarm-i2c.o` gated by `CONFIG_I2C_BOARDINFO`.
- Key symbols/deps: indicates both direct RTC access code and I2C board-info registration coexist in this platform subtree.
- Study notes: useful for seeing that RTC support is partly legacy board code rather than fully DT-driven.
