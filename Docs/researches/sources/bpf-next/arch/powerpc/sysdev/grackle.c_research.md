# Research: sources/bpf-next/arch/powerpc/sysdev/grackle.c

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/grackle.c`
- Purpose: setup for MPC106 “Grackle” PCI host bridge, extracted from older PowerMac PCI code.
- Key symbols/config: `GRACKLE_CFA()` config-address encoding, `grackle_set_loop_snoop()`, `setup_grackle()`, compat quirks for `"PowerMac1,1"` and `"AAPL,PowerBook1998"`.
- Dependencies/integration/risks: builds on `setup_indirect_pci()`; uses hardcoded config/data MMIO addresses and machine-compatibility strings, so platform matching is the main behavior switch.
