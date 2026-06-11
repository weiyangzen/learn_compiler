# Research: sources/bpf-next/arch/mips/loongson2ef/common/cs5536/cs5536_isa.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/common/cs5536/cs5536_isa.c`
Purpose: VSM for CS5536 ISA bridge PCI function config-space emulation plus a PCI quirk.

Important symbols/configuration: BAR handling is generalized via `divil_msr_reg[]`, `soft_bar_flag[]`, `sb_msr_reg[]`; `divil_lbar_enable/disable`, `pci_isa_write_bar`, `pci_isa_read_bar`, `pci_isa_write_reg`, `pci_isa_read_reg`; PCI fixup `cs5536_isa_mmio_always_on()` forces `dev->mmio_always_on = 1`.

Dependencies/integration: depends on CS5536 DIVIL/SB/GLCP MSRs and Linux PCI quirk infrastructure.

Risks: comment explains a real race: disabling southbridge MMIO during config can deadlock timer IRQ acknowledgment, so `mmio_always_on` is critical when MFGPT is in use.

Study notes: this is the richest CS5536 VSM file because the ISA bridge fronts many low-level blocks.
