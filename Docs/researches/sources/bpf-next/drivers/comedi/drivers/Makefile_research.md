# Research: sources/bpf-next/drivers/comedi/drivers/Makefile

Source group: `group-001200-ce7a3177c5a4`
Grouped report: `Docs/researches/groups/group-001200-ce7a3177c5a4_research.md`

## `sources/bpf-next/drivers/comedi/drivers/Makefile`
- Purpose: build manifest for individual COMEDI drivers and helper modules.
- Important configuration: `obj-$(CONFIG_...) += ...` ties each driver to a Kconfig symbol; `ccflags-$(CONFIG_COMEDI_DEBUG) := -DDEBUG` enables debug builds. `CONFIG_COMEDI_8255_SA` builds standalone `8255.o`, `CONFIG_COMEDI_8255_PCI` builds `8255_pci.o`, `CONFIG_COMEDI_TESTS` descends into `tests/`.
- Dependencies: the file expresses build-time integration only; notable shared modules include `comedi_8254.o`, `comedi_8255.o`, `mite.o`, `ni_routing` multi-object aggregation, and `addi_watchdog.o`.
- Integration role: shows which files in this subset are helper libraries versus end-user drivers, and which drivers are bus-specific (ISA/PCI/PCMCIA/USB).
- Risks/study notes: symbol names are the authoritative build switches; some drivers depend on helper objects from the same directory rather than being fully standalone.
