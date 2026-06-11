# Research: sources/bpf-next/drivers/power/sequencing/Kconfig

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/sequencing/Kconfig`
Purpose: configuration menu for the new power-sequencing subsystem and providers.

Important symbols/config: `POWER_SEQUENCING` enables the framework; visible providers in this subset are `POWER_SEQUENCING_QCOM_WCN` and `POWER_SEQUENCING_PCIE_M2`, while `POWER_SEQUENCING_TH1520_GPU` is declared but its implementation is not shown here.

Dependencies/integration: options depend on OF, PCI, SERIAL_DEV_BUS, AUXILIARY_BUS, or `COMPILE_TEST`, reflecting that pwrseq is provider-driven.

Risks/study notes: the subsystem is separate from `drivers/power/reset`; it coordinates shared power-up sequences for consumers rather than final machine reset/poweroff.
