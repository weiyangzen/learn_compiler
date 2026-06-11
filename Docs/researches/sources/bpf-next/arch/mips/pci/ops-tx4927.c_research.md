# Research: sources/bpf-next/arch/mips/pci/ops-tx4927.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/ops-tx4927.c`
- Purpose: Toshiba TX4927/TX4938 PCI controller setup, config access, error handling, and diagnostics.
- Key symbols/config: `tx4927_pci_ops` uses `mkaddr()` plus endian-aware `icd_read*/write*` accessors. `tx4927_pcibios_setup()` parses boot arguments (`trdyto=`, `retryto=`, `gbwc=`). `tx4927_pcic_setup()` initializes GB<->PCI windows, controller state, interrupts, arbiter, and command bits. There are rich debug helpers and a PCI error IRQ handler.
- Dependencies/integration: tied to `struct pci_controller`, `struct tx4927_pcic_reg`, TXX9 globals (`txx9_pci_err_action`), and board-specific quirk registration.
- Risks/study notes: this is more than `pci_ops`; it is controller bring-up logic. Big-endian handling, arbitration modes, and the error-interrupt policy are the main study areas.
