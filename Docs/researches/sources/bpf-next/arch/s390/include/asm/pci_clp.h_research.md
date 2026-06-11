# Research: sources/bpf-next/arch/s390/include/asm/pci_clp.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/pci_clp.h`
Defines the firmware CLP request/response ABI for PCI discovery and control. It contains packed request/response layouts for list/query/set operations, function-handle list entries, MIO info, group properties, utility strings, and return-code constants like `CLP_RC_SETPCIFN_*`. Integration is firmware-facing and consumed by zPCI probing code; risk is binary layout exactness and endianness/bitfield interpretation in packed CLP blocks.
