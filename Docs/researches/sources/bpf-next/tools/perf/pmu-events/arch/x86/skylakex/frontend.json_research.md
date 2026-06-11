# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/frontend.json

Source group: `group-004526-2dcf61098a31`
Grouped report: `Docs/researches/groups/group-004526-2dcf61098a31_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/frontend.json`
Purpose: Skylake-X front-end PMU event catalog for `perf`, focused on fetch/decode delivery, front-end cache/TLB misses, DSB/MITE/MS path usage, and front-end starvation after retirement.

- Important symbols/configuration:
  - Core schema is event records with `EventName`, `EventCode`, `UMask`, `Counter`, and optional modifiers like `CounterMask`, `PEBS`, `MSRIndex`/`MSRValue`, `Invert`, `EdgeDetect`, `AnyThread`.
  - `FRONTEND_RETIRED.*` is the densest family: same base `EventCode` `0xC6` plus MSR programming in `0x3F7` to distinguish DSB/iTLB/L1I/L2/STLB misses and latency thresholds (`LATENCY_GE_*`, bubble filters).
  - `IDQ.*` splits delivery sources among DSB, MITE, and microcode sequencer, with aliases such as `IDQ.ALL_DSB_CYCLES_4_UOPS` == `IDQ.DSB_CYCLES_OK`.
  - `ICACHE_*`, `BACLEARS.ANY`, `DECODE.LCP`/`ILD_STALL.LCP`, and `DSB2MITE_SWITCHES.*` describe fetch/tag/decode-path penalties.
- Dependencies:
  - Depends on Intel PMU encoding semantics visible in the fields: programmable counters `0,1,2,3`, PEBS support, and model-specific MSR filters.
  - Alias pairs require downstream tooling to preserve equivalent encodings without double-counting conceptual events.
- Integration role:
  - Provides the model-specific front-end event namespace that `perf` can expose for Skylake-X, especially for top-down diagnosis of fetch bandwidth, fetch latency, DSB miss, and decode path switching.
  - The many latency bucket variants are likely building blocks for higher-level metrics/grouping elsewhere in the same PMU data tree.
- Risks:
  - Heavy reuse of `EventCode 0x79` and `0xC6` means a wrong `UMask`, `CounterMask`, or `MSRValue` silently changes semantics.
  - Alias entries can drift in documentation or metadata even when encoding matches.
  - `PEBS` differs across near-identical events (`LATENCY_GE_1` uses `PEBS: 2`, most others `1`), which matters for sampling precision.
- Study notes:
  - Read this file as three clusters: fetch/decode penalties, instruction-cache/TLB miss attribution, and IDQ source accounting.
  - The `FRONTEND_RETIRED.LATENCY_GE_*` family is thresholded; compare thresholds and bubble qualifiers rather than treating them as unrelated events.
  - The DSB/MITE/MS names encode pipeline provenance directly and are useful for mapping front-end bottlenecks to architectural structures.
