# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/tlb.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v1/tlb.json`
This is the Neoverse V1 TLB event catalog for perf’s arm64 PMU tables, focused on L1/L2 TLB accesses, refills, and page-table walks. Key symbols are the standard `ArchStdEvent` names such as `L1D_TLB_REFILL`, `L2D_TLB`, `DTLB_WALK`, and read/write splits like `L1D_TLB_REFILL_RD`; they depend on shared arm64 event naming rather than local `EventCode`s. Its integration role is to expose V1-specific supported standard events to metric and event selection code; the main risk is semantic misreading because many counters explicitly exclude TLB maintenance, AT instructions, or faulting walks, so miss ratios are not interchangeable with broader “all translation activity” notions.
