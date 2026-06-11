# Research: sources/bpf-next/drivers/net/dsa/qca/Kconfig

Source group: `group-002374-c6a3426d862a`
Grouped report: `Docs/researches/groups/group-002374-c6a3426d862a_research.md`

## `sources/bpf-next/drivers/net/dsa/qca/Kconfig`
Purpose: Kconfig entry points for Qualcomm Atheros DSA switch drivers in this directory.

- Important symbols: `NET_DSA_AR9331`, `NET_DSA_QCA8K`, `NET_DSA_QCA8K_LEDS_SUPPORT`.
- Configuration: AR9331 and QCA8K are tristate drivers; QCA8K LED support is a dependent bool gated by `LEDS_CLASS` and `LEDS_TRIGGERS`.
- Dependencies: all require `NET_DSA`; both select `REGMAP`; taggers `NET_DSA_TAG_AR9331` and `NET_DSA_TAG_QCA` are auto-selected.
- Integration role: controls whether `ar9331.o`, `qca8k.o`, and optionally `qca8k-leds.o` are built.
- Risks: LED support is compile-time optional and depends on a somewhat unusual `LEDS_CLASS=y || LEDS_CLASS=NET_DSA_QCA8K` expression; feature availability can differ across built-in vs module configs.
- Study notes: useful for understanding feature slicing: base QCA8K switching works without LED offload support.
