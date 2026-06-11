# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/execution.json

Source group: `group-004461-1b8c1b235bd3`
Grouped report: `Docs/researches/groups/group-004461-1b8c1b235bd3_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/amdzen5/execution.json`
Purpose: Zen 5 execution/retirement event catalog covering retired instructions/ops, branch behavior, divider usage, retirement stalls, microcode, IBS tagging, and fused instructions.

Important symbols/configuration: base retire counters are `ex_ret_instr`, `ex_ret_ops`, branch families `ex_ret_brn*`, divider `ex_div_*`, and no-retire attribution `ex_no_retire.*`. `ex_ret_ucode_instr`/`ex_ret_ucode_ops` distinguish microcoded work. `ex_tagged_ibs_ops.*` exposes IBS tagging state.

Dependencies/integration: `pipeline.json` uses `ex_ret_ops`, `ex_ret_ucode_ops`, and `ex_no_retire.*`; `recommended.json` uses branch metrics via `ex_ret_brn` and `ex_ret_brn_misp`. These names form core cross-file dependencies.

Risks: `ex_no_retire.load_not_complete` has `UMask: "0xa2"`, unlike the simpler bitmasks nearby, so consumers should treat it as vendor-defined composition rather than a plain single-cause flag. Several branch counters overlap semantically; choosing the wrong numerator/denominator can subtly alter interpretation.

Study notes: for throughput analysis, start with `ex_ret_ops`; for branch quality, use `ex_ret_brn*`; for stall attribution, pair `ex_no_retire.not_complete` with `ex_no_retire.load_not_complete`.
