# Research: sources/bpf-next/drivers/comedi/drivers/ni_labpc_pci.c

Source group: `group-001206-9454b852226c`
Grouped report: `Docs/researches/groups/group-001206-9454b852226c_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_labpc_pci.c`
Purpose: PCI front-end for the NI PCI-1200, reusing the Lab-PC common implementation but switching to MMIO and PCI resource management. It is the PCI sibling of `ni_labpc.c` and `ni_labpc_cs.c`.

Important symbols/configuration: `labpc_pci_boards[]` declares one board, `ni_pci-1200`. `labpc_pci_mite_init()` temporarily maps BAR0 and programs the MITE window to BAR1, after which `dev->mmio = pci_ioremap_bar(pcidev, 1)` and `labpc_common_attach()` can operate against MMIO via the function-pointer abstraction.

Dependencies/integration: Uses Comedi PCI helpers and `ni_labpc.h`. The shared code detects `dev->mmio` and installs `labpc_readb/labpc_writeb` accessors.

Risks/study notes: This file relies on the common attach path to request the IRQ, so PCI attach does not explicitly call `request_irq()` itself. The MITE setup sequence matches several other NI PCI drivers in this subset, which is a recurring hardware requirement.
