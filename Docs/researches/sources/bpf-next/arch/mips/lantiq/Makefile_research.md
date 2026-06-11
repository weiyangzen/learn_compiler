# Research: sources/bpf-next/arch/mips/lantiq/Makefile

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lantiq/Makefile`
Purpose: build wiring for common Lantiq arch code plus SoC-family subdirectories.

Important symbols/configuration: always builds `irq.o clk.o prom.o`; adds `early_printk.o` under `CONFIG_EARLY_PRINTK`; selects `xway/` or `falcon/` by SoC config.

Dependencies/integration: mirrors `Kconfig` choices and establishes common-vs-family code split.

Risks: none beyond normal build selection.

Study notes: useful as the map for where platform init lives.
