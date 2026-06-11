# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/pipeline.json

Source group: `group-004461-1b8c1b235bd3`
Grouped report: `Docs/researches/groups/group-004461-1b8c1b235bd3_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/pipeline.json`
Purpose: Zen 6 derived pipeline metrics, again implementing a top-down-style view over dispatch/retire behavior.

Important symbols/configuration: metric set is structurally identical to Zen 5: `total_dispatch_slots`, Level-1 buckets, and Level-2 splits for frontend, bad speculation, backend, and retiring. Expressions still use `d_ratio(...)` and raw `cpu@...cmask=0x8@` selectors.

Dependencies/integration: depends on zen6 decode, execution, load-store, and branch-prediction names. The key generation-specific dependency shift is `bp_fe_redir.resync` instead of Zen 5’s external `bp_redirects.resync`.

Risks: semantics rely on the exact same unit discipline as Zen 5, so slot-vs-op mistakes remain the main hazard. Because this file reuses formulas almost verbatim, stale copied event names are a maintenance risk, though the visible expressions do appear updated for the resync event.

Study notes: this is the quickest cross-generation comparison point for seeing which low-level name changes were abstracted away successfully and which were not.
