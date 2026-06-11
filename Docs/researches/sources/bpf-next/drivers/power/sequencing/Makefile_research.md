# Research: sources/bpf-next/drivers/power/sequencing/Makefile

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/sequencing/Makefile`
Purpose: build glue for the power-sequencing framework and provider drivers.

Important symbols/config: `pwrseq-core.o` is built from `core.o` when `CONFIG_POWER_SEQUENCING=y/m`; provider objects are `pwrseq-qcom-wcn.o`, `pwrseq-thead-gpu.o`, and `pwrseq-pcie-m2.o`.

Dependencies/integration: mirrors the sequencing Kconfig symbols.

Risks/study notes: the Makefile references `pwrseq-thead-gpu.o`, but that source is outside the provided subset.
