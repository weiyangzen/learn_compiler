# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereex/memory.json

Source group: `group-004534-c4f6c9caadac`
Grouped report: `Docs/researches/groups/group-004534-c4f6c9caadac_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereex/memory.json`
- Purpose: memory-focused Westmere-EX event subset, centered on misalignment plus DRAM/LLC-miss filtered offcore responses.
- Important symbols/config: one local core event `MISALIGN_MEM_REF.STORE`, then a large `OFFCORE_RESPONSE.*` matrix using `EventCode: 0xB7`, `MSRIndex: 0x1A6`, and `MSRValue` encodings for `ANY_DRAM`, `ANY_LLC_MISS`, `LOCAL_DRAM`, and `REMOTE_DRAM` across request classes such as `ANY_DATA`, `DEMAND_DATA_RD`, `PF_IFETCH`, and `PREFETCH`.
- Dependencies/integration role: depends on the same offcore-response filter mechanism seen in `cache.json`, but organized specifically around memory locality and LLC-miss interpretation. These definitions are likely intended for higher-level memory-latency and NUMA locality analysis.
- Risks: counter restriction is consistently `Counter: "2"` for offcore-response events, so combinations are limited. The dense `MSRValue` matrix is error-prone, and overlap with cache/offcore entries in `cache.json` means category boundaries are editorial, not hardware-enforced.
- Study notes: this file is best read as a filtered projection of the general offcore-response space: request class on one axis, response locality on the other.
