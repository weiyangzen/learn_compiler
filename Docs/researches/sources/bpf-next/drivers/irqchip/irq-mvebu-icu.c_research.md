# Research: sources/bpf-next/drivers/irqchip/irq-mvebu-icu.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-mvebu-icu.c`
- Purpose: Marvell ICU wired-to-MSI bridge supporting NSR and SEI subsets, with legacy one-node binding compatibility.
- Important symbols: `struct mvebu_icu`, `struct mvebu_icu_msi_data`, `mvebu_icu_translate()`, `mvebu_icu_init()`, `mvebu_icu_write_msi_msg()`, MSI templates for NSR/SEI, subset probe, root probe.
- Dependencies/integration: creates MSI device domains under platform MSI parents; programs ICU `INT_CFG` entries when MSI messages are written; child subset devices come either from subnodes or a legacy self-probe path.
- Risks: legacy/new binding duality is handled by a static jump label, so mixed bindings are not supported; one-time domain initialization depends on first nonzero MSI message; SATA ports 0/1 are forcibly aliased to the same GIC interrupt programming.
- Study notes: critical distinction is NSR level-MSI vs SEI edge-MSI, reflected both in templates and in which set/clear address registers are initialized.
