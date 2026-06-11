# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/tlb.json

Source group: `group-004451-e858edde4d52`
Grouped report: `Docs/researches/groups/group-004451-e858edde4d52_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/nvidia/t410/tlb.json`
Describes TLB access, refill, and table-walk behavior for arm64 T410 with a large architectural taxonomy and a few vendor refinements for demand vs prefetch refill splits. Important symbols are the L1/L2 instruction/data TLB access/refill pairs, walk counters (`DTLB_WALK`, `ITLB_WALK`, per-cycle variants), walk-step/hardware-update events, demand vs prefetch distinctions, and size-based walk outcomes (`*_LARGE`, `*_SMALL`). Dependencies are other architectural cache/TLB names and perf’s standard arm64 event mapping; some descriptions reference aliasing behavior such as `DTLB_WALK_BLOCK`/`PAGE`. Integration role is giving perf enough metadata to build dTLB/iTLB miss metrics and diagnose whether misses stop in lower-level TLBs or spill into table walks. Risks include many subtly different inclusion rules around prefetches, AT instructions, hardware prefetchers, and faulted walks. Study note: read descriptions carefully because “refill,” “walk,” and “access” each have different fault and prefetch semantics.
