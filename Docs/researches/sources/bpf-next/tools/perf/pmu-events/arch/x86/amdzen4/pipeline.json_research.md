# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/pipeline.json

Source group: `group-004460-16e0965bb7ff`
Grouped report: `Docs/researches/groups/group-004460-16e0965bb7ff_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen4/pipeline.json`
- Purpose: Zen 4 derived top-down style pipeline metric layer.
- Important symbols/config: `total_dispatch_slots = 6 * ls_not_halted_cyc` is the central denominator; level-1 metrics split work into `frontend_bound`, `bad_speculation`, `backend_bound`, `smt_contention`, and `retiring`, and level-2 metrics refine those using `ex_no_retire.*`, `resyncs_or_nc_redirects`, `ex_ret_ucode_ops`, and raw `cpu@...cmask=0x6@` syntax.
- Dependencies/integration/risks: this file composes events from `core.json`, `other.json`, and `branch.json`; the key risk is parser/evaluation support, because formulas depend on chained metric reuse, perf event modifiers, and sane divide-by-zero handling.
