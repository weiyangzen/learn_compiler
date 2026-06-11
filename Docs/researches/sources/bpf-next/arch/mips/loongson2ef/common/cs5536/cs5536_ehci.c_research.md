# Research: sources/bpf-next/arch/mips/loongson2ef/common/cs5536/cs5536_ehci.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/common/cs5536/cs5536_ehci.c`
Purpose: VSM for CS5536 EHCI PCI function config-space emulation.

Important symbols/configuration: `pci_ehci_write_reg()` programs command bits, BAR0 mapping, legacy SMI enable, and frame-length adjustment through USB/GLIU/GLCP MSRs; `pci_ehci_read_reg()` synthesizes standard config-space fields.

Dependencies/integration: same VSM framework as other CS5536 functions.

Risks: BAR0 handling assumes memory BAR semantics only; unsupported registers default to zero/no-op.

Study notes: compare with ACC/IDE to see the shared config emulation pattern.
