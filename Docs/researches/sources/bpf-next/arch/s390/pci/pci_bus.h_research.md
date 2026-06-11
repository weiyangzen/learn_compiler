# Research: sources/bpf-next/arch/s390/pci/pci_bus.h

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/s390/pci/pci_bus.h`
Public interface for the s390 zPCI bus layer. It exposes register/unregister, scan/remove helpers, safe iteration with `zpci_bus_for_each()`, zdev kref helpers, domain/resource helpers, and `zdev_from_bus()` lookup; it depends on `struct zpci_dev`/`struct zpci_bus` definitions from included PCI headers. Integration role is mostly contract and iteration safety; study note: this header tells you which bus operations other s390 PCI files are allowed to call.
