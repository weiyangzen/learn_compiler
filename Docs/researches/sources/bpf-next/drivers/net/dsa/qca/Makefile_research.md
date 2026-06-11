# Research: sources/bpf-next/drivers/net/dsa/qca/Makefile

Source group: `group-002374-c6a3426d862a`
Grouped report: `Docs/researches/groups/group-002374-c6a3426d862a_research.md`

## `sources/bpf-next/drivers/net/dsa/qca/Makefile`
Purpose: maps QCA DSA Kconfig symbols to object composition.

- Important symbols: `obj-$(CONFIG_NET_DSA_AR9331)`, `obj-$(CONFIG_NET_DSA_QCA8K)`, `qca8k-y`, conditional inclusion of `qca8k-leds.o`.
- Integration role: `qca8k.o` is a composite object built from `qca8k-common.o` and `qca8k-8xxx.o`, plus `qca8k-leds.o` when enabled.
- Dependencies: directly mirrors the Kconfig layering.
- Risks: none in logic, but it reveals that core QCA8K functionality is split between common helpers and chip-family probe/runtime code.
- Study notes: read `qca8k-common.c` and `qca8k-8xxx.c` together; neither is standalone.
