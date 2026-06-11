# Research: sources/bpf-next/drivers/misc/cardreader/Makefile

Source group: `group-002301-290d990e8ff3`
Grouped report: `Docs/researches/groups/group-002301-290d990e8ff3_research.md`

## `sources/bpf-next/drivers/misc/cardreader/Makefile`
- Purpose: build wiring for Alcor and Realtek card-reader controller drivers.
- Key symbols/config: `alcor_pci.o`, composite `rtsx_pci.o` from `rtsx_pcr.o` plus many chip-specific source files, and `rtsx_usb.o`.
- Dependencies/integration: Realtek PCI support is a shared core with per-chip parameter/ops files; chip objects listed here are the active subset for that core.
- Risks/study notes: the object list shows which chip files are merely per-variant configuration layers rather than standalone drivers.
