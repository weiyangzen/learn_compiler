# Research: sources/bpf-next/drivers/net/ethernet/brocade/bna/Kconfig

Source group: `group-002419-d3065d177e99`
Grouped report: `Docs/researches/groups/group-002419-d3065d177e99_research.md`

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/Kconfig`
- Purpose: Kconfig entry for the Brocade/QLogic `bna` 10Gb Ethernet driver.
- Key symbols/config: `config BNA` is `tristate`, depends on `PCI`, builds module `bna`, and advertises support for BR-series 1010/1020/1860 CEE-capable cards.
- Dependencies/integration: connects the driver into the kernel build/config system and controls whether the `bna` module or built-in objects are produced.
- Risks/study notes: support statement is narrow and hardware-specific; this symbol is the sole build switch consumed by the Brocade makefiles shown here.
