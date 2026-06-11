# Research: sources/bpf-next/arch/mips/loongson2ef/common/cs5536/cs5536_ide.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/common/cs5536/cs5536_ide.c`
Purpose: VSM for CS5536 IDE PCI function config-space emulation.

Important symbols/configuration: `pci_ide_write_reg()` handles command/status/cacheline, BAR4, and several IDE-specific tuning/power registers; `pci_ide_read_reg()` synthesizes matching config-space state from MSRs.

Dependencies/integration: uses IDE-, GLIU-, SB-, and GLCP-related MSRs.

Risks: only BAR4 is implemented as active BAR; write paths silently ignore many standard header fields.

Study notes: this file exposes more device-specific config than ACC/EHCI.
