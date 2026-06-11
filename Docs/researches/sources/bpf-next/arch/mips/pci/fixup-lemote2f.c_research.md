# Research: sources/bpf-next/arch/mips/pci/fixup-lemote2f.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/fixup-lemote2f.c`
- Purpose: Lemote 2F/CS5536 IRQ routing and device-specific PCI fixups.
- Key symbols/config: `irq_tab` defines slot/pin to platform IRQ pin mapping; `pcibios_map_irq()` handles normal slots and special-cases CS5536 multifunction southbridge functions. Fixups program CS5536 ISA/IDE/audio/USB behavior and a NEC USB quirk.
- Dependencies/integration: depends on Loongson IRQ base, CS5536 register definitions, MSR helpers (`_rdmsr/_wrmsr`), and PCI fixup registration.
- Risks/study notes: logging suggests this code was used for bring-up/debug. CS5536 function-specific handling writes `PCI_INTERRUPT_LINE`, so routing and config-state are coupled.
