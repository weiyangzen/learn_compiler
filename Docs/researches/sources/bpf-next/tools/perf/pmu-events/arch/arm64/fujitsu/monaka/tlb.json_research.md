# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/tlb.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/tlb.json`
A large Monaka TLB schema combining architected walk/access aliases with raw per-page-size access/refill counters for L1I, L1D, L2I, and L2D over page sizes from 4K to 16G. It is the most page-size-specific file in this subset and supports both miss-rate and walk-latency studies. Risks: accesses and refills are easy to conflate, and the file gives no explicit aggregation rules beyond naming.
