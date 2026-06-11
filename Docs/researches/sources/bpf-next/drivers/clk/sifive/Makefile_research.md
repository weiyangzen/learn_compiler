# Research: sources/bpf-next/drivers/clk/sifive/Makefile

Source group: `group-001180-f97604a9f6d9`
Grouped report: `Docs/researches/groups/group-001180-f97604a9f6d9_research.md`

## `sources/bpf-next/drivers/clk/sifive/Makefile`
Builds `sifive-prci.o` when `CONFIG_CLK_SIFIVE_PRCI` is enabled. This is the entire integration point from Kconfig to the actual driver object; no runtime logic is present.
