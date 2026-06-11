# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/pipeline.json

Source group: `group-004461-1b8c1b235bd3`
Grouped report: `Docs/researches/groups/group-004461-1b8c1b235bd3_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/pipeline.json`
Purpose: derived Zen 5 pipeline metrics, effectively a top-down analysis layer over lower-level PMU events.

Important symbols/configuration: `total_dispatch_slots` is the base derived metric `8 * ls_not_halted_cyc`. Level-1 buckets are `frontend_bound`, `bad_speculation`, `backend_bound`, `smt_contention`, and `retiring`. Level-2 splits refine frontend latency vs bandwidth, bad speculation from mispredicts vs resyncs, backend by memory vs CPU, and retiring by fastpath vs microcode. Expressions use `d_ratio(...)`, metric composition, and a raw perf event selector with `cmask=0x8`.

Dependencies/integration: depends on decode, execution, load-store, and branch-prediction events. Notably it references `bp_redirects.resync`, which is outside the visible subset and therefore an external dependency for this file.

Risks: formulas mix slot-based and op-based quantities intentionally; editing them requires preserving units. The raw selector string inside `frontend_bound_by_latency` is fragile. Missing referenced events from the architecture set would break metric resolution.

Study notes: treat this as the semantic layer above raw PMU JSONs. Understanding the exact denominator choice is critical before reusing or modifying any metric.
