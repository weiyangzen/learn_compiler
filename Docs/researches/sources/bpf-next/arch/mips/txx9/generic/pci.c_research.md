# Research: sources/bpf-next/arch/mips/txx9/generic/pci.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/txx9/generic/pci.c`
- Purpose/integration: shared TXx9 PCI support: early 66MHz capability scan, PCI resource/controller allocation, platform PCI init, boot-arg parsing, and fixups/quirks.
- Key symbols/deps: `txx9_pci66_check()`, `txx9_primary_pcic`, `txx9_alloc_pci_controller()`, `txx9_arch_pci_init()`, global options `txx9_pci_option` / `txx9_pci_err_action`, SMSC/i8259 bridge helpers under `CONFIG_TOSHIBA_FPCIB0`, `tc35815_fixup()`, `final_fixup()`, `pcibios_map_irq()`, and `txx9_pcibios_setup()`.
- Risks/study notes: resource auto-allocation halves requested windows until something fits. `pcibios_map_irq()` depends on function pointer `txx9_pci_map_irq`; the visible code sets it inside `txx9_pcibios_setup()`, so initialization order is worth tracing when studying PCI bring-up.
