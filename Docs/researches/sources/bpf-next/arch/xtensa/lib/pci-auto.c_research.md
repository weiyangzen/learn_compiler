# Research: sources/bpf-next/arch/xtensa/lib/pci-auto.c

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/lib/pci-auto.c`
- Purpose: simple PCI bus autoconfiguration library for Xtensa platforms.
- Key symbols/config: `pciauto_bus_scan()` recursively enumerates devices/bridges, sizes BARs by writing all ones, allocates from descending `pciauto_upper_iospc/memspc`, and programs bridge windows. `tuntap` not here; that is ISS networking.
- Dependencies/integration: depends on `struct pci_controller`, platform `map_irq`, and raw config-space ops. Uses static scratch `pci_dev`/`pci_bus` objects rather than the normal full PCI core enumeration path.
- Risks/study notes: allocation arithmetic relies on BAR masks being negative-sized encodings. Bridge window setup is simplistic and assumes 32-bit I/O space and a fixed prefetchable-memory reservation scheme.
