# Research: sources/bpf-next/arch/sh/drivers/pci/fixups-sdk7786.c

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/drivers/pci/fixups-sdk7786.c`
Purpose: command-line and FPGA-controlled PCIe slot muxing for SDK7786. Key symbols: `slot4en`, `pcibios_setup()`, `sdk7786_pci_init()`, FPGA `PCIECR` bits. Dependencies/integration: runs at `postcore_initcall`, reading/writing FPGA mux state before PCIe enumeration. Risks/study notes: slot 4 activation can intentionally make slot 3 unreachable and returns `-EBUSY` if presence resistors indicate a conflict.
