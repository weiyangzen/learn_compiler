# Research: sources/bpf-next/drivers/soc/Makefile

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/Makefile`
- Purpose: top-level build aggregation for SoC driver subdirectories.
- Important symbols/configuration: unconditional and conditional `obj-*` inclusions select vendor directories; e.g. `obj-y += apple/`, `obj-y += qcom/`, `obj-$(CONFIG_ARCH_AT91) += atmel/`.
- Dependencies: Kbuild configuration symbols determine what gets descended into.
- Integration role: build-time counterpart to `drivers/soc/Kconfig`.
- Risks/study notes: a vendor subtree can be reachable in Kconfig yet not built without corresponding `obj-*` wiring here.
