# Research: sources/bpf-next/drivers/gpib/tnt4882/mite.c

Source group: `group-001307-5ca02c59bb3f`
Grouped report: `Docs/researches/groups/group-001307-5ca02c59bb3f_research.md`

## `sources/bpf-next/drivers/gpib/tnt4882/mite.c`
- Purpose: support code for NI’s MITE PCI interface chip, adapted from Comedi, used by TNT4882 PCI boards for BAR discovery, enablement, and MMIO mapping.
- Key symbols: global `mite_devices` list, `mite_init()` PCI scan, `mite_setup()` BAR enable/request/map, `mite_unsetup()` teardown, and `mite_cleanup()` list destruction.
- Dependencies and integration: depends on Linux PCI/MMIO APIs and `mite.h`; `tnt4882_gpib.c` searches `mite_devices` to bind a GPIB board to an unused PCI MITE instance.
- Resource model: BAR0 is mapped as MITE registers, BAR1 as DAQ/device registers, and `MITE_IODWBSR` is programmed with `daq_phys_addr | WENAB` to expose the board window.
- Risks/study notes: this code keeps its own global discovered-device list instead of relying on a rich PCI probe path; `mite_setup()` has intermediate-failure paths after region requests/mappings that do not visibly unwind earlier steps; `mite_cleanup()` only frees list nodes and decrefs `pci_dev`, leaving per-device BAR cleanup to explicit `mite_unsetup()` callers.
