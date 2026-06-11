# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/uncore-interconnect.json

Source group: `group-004511-8a197fe4d08f`
Grouped report: `Docs/researches/groups/group-004511-8a197fe4d08f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/uncore-interconnect.json`
Purpose: Meteor Lake uncore interconnect and arbitration event catalog for `ARB` and `HAC_ARB`.

Important symbols/configuration: events track data occupancy (`UNC_ARB_DAT_OCCUPANCY.RD`), coherent request tracker allocation, request classes (`...REQ_TRK_REQUEST.DRD`), and transaction totals/reads/writes (`UNC_HAC_ARB_TRANSACTIONS.*`). All entries are `PerPkg: "1"`; one event is flagged `Experimental: "1"`.

Dependencies/integration role: these counters model interconnect request flow and coherent traffic outside the core PMU. `Unit` distinguishes arbitration block instances (`ARB` vs `HAC_ARB`).

Risks: naming is close but not identical across request trackers, coherent trackers, and transactions, so misreading request allocation as completed traffic is easy. The experimental flag suggests unstable semantics or incomplete validation.

Study notes: separate occupancy, request allocation, and transaction completion mentally; they measure different pipeline stages of interconnect activity.
