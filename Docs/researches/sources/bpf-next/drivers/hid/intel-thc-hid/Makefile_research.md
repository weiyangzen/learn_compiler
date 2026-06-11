# Research: sources/bpf-next/drivers/hid/intel-thc-hid/Makefile

Source group: `group-001870-3b285e40d144`
Grouped report: `Docs/researches/groups/group-001870-3b285e40d144_research.md`

## `sources/bpf-next/drivers/hid/intel-thc-hid/Makefile`
Purpose: build composition for THC HID modules. Important configuration: `intel-thc.o` aggregates core THC pieces, `intel-quickspi.o` and `intel-quicki2c.o` aggregate transport-specific PCI/HID/protocol objects, and `ccflags-y += -I $(src)/intel-thc` exposes shared local headers.

Dependencies/integration: ties Kconfig symbols to object groups and defines how code in sibling directories shares the THC core include path. Risks/study notes: transport modules are deliberately layered on the common THC core rather than duplicating low-level hardware code.
