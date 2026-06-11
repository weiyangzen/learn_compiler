# Research: sources/bpf-next/include/linux/pci-tph.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/pci-tph.h`
Purpose: API for PCIe TLP Processing Hints and steering tags. Important symbols are `enum tph_mem_type` and helpers such as `pcie_tph_set_st_entry()`, `pcie_tph_get_cpu_st()`, `pcie_enable_tph()`, and table size/location queries. Dependency is mostly implicit PCI core; integration role is optimization/control of request steering to volatile vs persistent memory targets. Risks/study notes: the memory-type distinction is firmware-spec-driven and must be supplied by callers; disabled-config stubs uniformly return `-EINVAL` or no-op.
