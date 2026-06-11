# Research: sources/bpf-next/tools/perf/pmu-events/arch/nds32/n13/atcpmu.json

Source group: `group-004451-e858edde4d52`
Grouped report: `Docs/researches/groups/group-004451-e858edde4d52_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/nds32/n13/atcpmu.json`
Defines Andes NDS32 N13 ATCPMU events with explicit raw codes and short descriptions. Important symbols cover branch behavior, prefetch, return/jump instruction classes, synchronization/cache-control instructions, interrupts/exceptions, completed loads/stores, TLB and memory-level accesses, several stall types, BIU cycle/request counters, and compressed/unaligned/special instruction classes. Dependencies are the NDS32 PMU implementation and perf’s JSON mapping layer. Integration role is architecture/vendor-specific exposure of PMU events for an otherwise uncommon ISA. Risks include inconsistent naming/spelling (`legal_unalined_dcache_access`, “LEAGAL”), which matters if downstream tooling assumes polished taxonomies. Study note: code ranges loosely separate base events (`0x1xx`) from related miss/error variants (`0x2xx`).
