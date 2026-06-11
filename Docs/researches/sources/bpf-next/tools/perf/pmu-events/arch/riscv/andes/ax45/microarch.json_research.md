# Research: sources/bpf-next/tools/perf/pmu-events/arch/riscv/andes/ax45/microarch.json

Source group: `group-004455-be6575bdeebb`
Grouped report: `Docs/researches/groups/group-004455-be6575bdeebb_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/riscv/andes/ax45/microarch.json`
Purpose: AX45 microarchitectural stall, uncached-bus, TLB, and branch-mispredict counters. Important symbols include wait-cycle events (`cycle_wait_*`), TLB access/miss counters, and branch prediction failures split by condition and return-target cases. Integration role is to complement the instruction and memory tables with latency/root-cause visibility. Risks/study notes: codes are not monotonic because they appear grouped by functional block; descriptions imply pipeline-stall attribution, but exact overlap between wait-cycle and miss events is not specified here.
