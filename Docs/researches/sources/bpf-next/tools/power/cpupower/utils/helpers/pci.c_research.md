# Research: sources/bpf-next/tools/power/cpupower/utils/helpers/pci.c

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/helpers/pci.c`
Small libpci wrapper for locating devices by domain/bus/slot/function/vendor/device. Key functions are `pci_acc_init` and the convenience `pci_slot_func_init`. Dependencies are x86 build guards and libpci. Integration role is support code for AMD boost-state and Fam14h idle monitoring. Risks: ownership is manual; callers must remember to `pci_cleanup`, and matching is limited to scanned devices visible to libpci.
