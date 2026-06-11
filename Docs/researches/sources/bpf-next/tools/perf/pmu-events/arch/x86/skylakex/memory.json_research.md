# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/memory.json

Source group: `group-004526-2dcf61098a31`
Grouped report: `Docs/researches/groups/group-004526-2dcf61098a31_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/memory.json`
Purpose: Skylake-X memory/offcore/transactional-memory PMU catalog covering L3-miss activity, offcore response classification, demand-load latency sampling, machine clears from memory ordering, and TSX/HLE/RTM behavior.

- Important symbols/configuration:
  - `CYCLE_ACTIVITY.*` supplies outstanding-miss and stall views for L3 misses.
  - `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` uses `EventCode 0xcd`, `Data_LA: 1`, and `MSRIndex 0x3F6` with threshold-selecting `MSRValue`; these are latency-sampling events, not simple counts.
  - `OFFCORE_REQUESTS*` records queue occupancy/request counts for L3-miss demand reads.
  - `OFFCORE_RESPONSE.*` is the dominant family: same base event codes `0xB7, 0xBB` plus `MSRIndex 0x1a6,0x1a7` and large `MSRValue` bitmasks that classify request type, miss level, snoop result, and DRAM locality.
  - `HLE_RETIRED.*`, `RTM_RETIRED.*`, `TX_EXEC.MISC*`, and `TX_MEM.*` cover transactional execution lifecycle and abort causes.
  - `MACHINE_CLEARS.MEMORY_ORDERING` carries explicit errata marker `SKL089`.
- Dependencies:
  - Strong dependency on model-specific offcore response MSR programming; correct semantics require both event select and paired response-mask MSRs.
  - TSX/HLE/RTM events depend on processor transactional-memory support and on precise interpretation of abort categories.
- Integration role:
  - Supplies perf’s low-level vocabulary for memory-bound/top-down analysis, especially remote-vs-local DRAM, remote cache forwarding/HITM, and demand-vs-prefetch breakdowns.
  - Enables profiling of transactional-memory pathologies alongside ordinary memory latency issues in the same PMU dataset.
- Risks:
  - The `OFFCORE_RESPONSE.*` table is highly repetitive and mask-heavy; copy/paste errors in `MSRValue` would be hard to spot and could mislabel locality or request type.
  - Similar names differ only by one axis (`ALL` vs `DEMAND`, `PF_L2` vs `PF_L3`, `REMOTE_HITM` vs `REMOTE_HIT_FORWARD`), so downstream use is error-prone without careful filtering.
  - `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` reports sampled long-latency loads, not exhaustive latency histograms.
- Study notes:
  - The offcore naming scheme is systematic: `request-class.miss-level.response-source`.
  - The file has two conceptual halves: memory hierarchy/offcore traffic, then TSX/HLE/RTM.
  - For ABI/tooling relevance, `MSRIndex`/`MSRValue` fields here are the most critical data, because they carry the actual offcore-response selector encoding.
