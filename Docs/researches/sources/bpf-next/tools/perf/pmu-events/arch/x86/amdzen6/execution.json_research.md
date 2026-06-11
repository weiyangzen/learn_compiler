# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/execution.json

Source group: `group-004461-1b8c1b235bd3`
Grouped report: `Docs/researches/groups/group-004461-1b8c1b235bd3_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen6/execution.json`
Purpose: Zen 6 execution/retirement PMU catalog, with branch, divider, no-retire, microcode, IBS, and memory-profiler IBS support.

Important symbols/configuration: core counters remain `ex_ret_instr`, `ex_ret_ops`, `ex_ret_brn*`, `ex_div_*`, `ex_no_retire.*`, `ex_ret_ucode_*`, and `ex_ret_fused_instr`. Zen 6 adds a second IBS family `ex_mprof_ibs_ops.*` for memory profiling, and expands the tagged/filtered/valid lifecycle under `ex_tagged_ibs_ops.*`.

Dependencies/integration: `amdzen6/pipeline.json` uses `ex_ret_ops`, `ex_ret_ucode_ops`, and `ex_no_retire.*`. Branch counters pair with `bp_fe_redir.resync` in derived metrics.

Risks: `ex_no_retire.all` present in Zen 5 is absent here, so metrics must use the available subevents directly. Multiple near-duplicate branch names (`ex_ret_brn_ind`, `ex_ret_brn_uncond`, `ex_ret_brn_cond`) raise portability risks for copied formulas.

Study notes: the main Zen 6-specific addition in this subset is richer IBS observability, especially the separate memory-profiler tagged-op counters.
