# Research: sources/bpf-next/arch/mips/loongson2ef/common/cs5536/cs5536_acc.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/common/cs5536/cs5536_acc.c`
Purpose: VSM for CS5536 ACC PCI function config-space emulation.

Important symbols/configuration: `pci_acc_write_reg()` and `pci_acc_read_reg()` translate PCI config writes/reads into MSR operations for command/status/BAR/interrupt setup; BAR probing uses `SOFT_BAR_ACC_FLAG`.

Dependencies/integration: depends on CS5536 MSR access helpers and config-space constants from `cs5536_pci.h`; likely called from a central CS5536 PCI emulation layer not shown here.

Risks: behavior is very register-magic-driven; only selected config registers are implemented, others silently ignore/read zero.

Study notes: common pattern across CS5536 VSM files is BAR-size probe via soft flags plus MSR-backed config emulation.
