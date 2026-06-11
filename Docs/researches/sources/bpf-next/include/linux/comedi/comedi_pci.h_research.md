# Research: sources/bpf-next/include/linux/comedi/comedi_pci.h

Source group: `group-003749-32ab4c95c5e5`
Grouped report: `Docs/researches/groups/group-003749-32ab4c95c5e5_research.md`

## `sources/bpf-next/include/linux/comedi/comedi_pci.h`
- Purpose: PCI bus glue for COMEDI drivers.
- Important symbols/configuration: vendor IDs not in generic PCI headers, device conversion helper, enable/disable/detach helpers, auto-config entrypoints, driver register/unregister helpers, and `module_comedi_pci_driver()` boilerplate macro.
- Dependencies: PCI core plus COMEDI core.
- Integration role: standardizes how a PCI driver binds a COMEDI low-level driver to PCI probe/remove and resource management.
- Risks: `comedi_pci_enable()` and auto-config paths imply ownership transfer between PCI and COMEDI layers; misordered teardown could leak or double-release resources.
- Study notes: compare with the PCMCIA/USB headers: they all provide similar bus-adapter patterns around COMEDI core registration.
