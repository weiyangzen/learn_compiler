# Research: sources/bpf-next/arch/mips/loongson2ef/common/cs5536/Makefile

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/common/cs5536/Makefile`
Purpose: build list for CS5536 virtual support modules and optional MFGPT timer.

Important symbols/configuration: always builds PCI/IDE/ACC/OHCI/ISA/EHCI VSM objects under `CONFIG_CS5536`; adds `cs5536_mfgpt.o` under `CONFIG_CS5536_MFGPT`.

Dependencies/integration: these files emulate PCI config-space views for southbridge functions.

Risks: none.

Study notes: “Virtual Support Module” is the organizing concept for the following files.
