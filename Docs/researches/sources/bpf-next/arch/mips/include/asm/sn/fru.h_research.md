# Research: sources/bpf-next/arch/mips/include/asm/sn/fru.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sn/fru.h`
- Purpose: simple FRU-style confidence data structures for memory, CPU, and PCI fault attribution.
- Important symbols: `confidence_t`, `kf_mem_t`, `kf_cpu_t`, `kf_pci_bus_t`, and maximum DIMM/PCI device counts.
- Integration: likely used by diagnostics/error-reporting code to communicate “how likely this component is bad.”
- Risks/study notes: this is data-only and intentionally small; max counts are fixed compile-time assumptions, so format is not generalized.
