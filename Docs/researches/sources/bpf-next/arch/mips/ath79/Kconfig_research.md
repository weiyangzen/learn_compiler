# Research: sources/bpf-next/arch/mips/ath79/Kconfig

Source group: `group-000767-59a67cc5fc3a`
Grouped report: `Docs/researches/groups/group-000767-59a67cc5fc3a_research.md`

## `sources/bpf-next/arch/mips/ath79/Kconfig`
Purpose: Kconfig feature matrix for ATH79 SoC subfamilies and PCI support.

Important symbols/configuration: defines hidden bools for `SOC_AR71XX`, `SOC_AR724X`, `SOC_AR913X`, `SOC_AR933X`, `SOC_AR934X`, `SOC_QCA955X`; selects `HAVE_PCI`/`PCI_AR724X` where relevant; `PCI_AR724X` is a separate bool.

Dependencies: gated by outer `if ATH79`.

Integration role: selects which ATH79 hardware blocks and optional PCI support are compiled in.

Risks: these are `def_bool n`, so enablement must come from higher-level config/selectors.

Study notes: this subset only shows clock/common Kbuild, not the full ATH79 machine.
