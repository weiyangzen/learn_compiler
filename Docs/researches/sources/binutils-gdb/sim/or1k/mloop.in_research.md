# Research: sources/binutils-gdb/sim/or1k/mloop.in

Source group: `group-000633-e43abdb75947`
Grouped report: `Docs/researches/groups/group-000633-e43abdb75947_research.md`

## `sources/binutils-gdb/sim/or1k/mloop.in`
- Purpose: shell-template input for generating the OR1K simulator main loop. It emits C fragments for support routines, extraction loops, and execution loops under different execution/cache modes.
- Important symbols/behavior: `extract()` calls `@cpu@_decode`, then `@cpu@_fill_argbuf`, and optionally trace/profile setup. `execute()` wraps per-instruction before/after hooks, tracing, profiling, and dispatch to `sem_fast` or `sem_full`. Template variants cover `simple`, `scache`, and `pbb` extraction plus `full`/`fast` execution.
- Dependencies: relies on generator substitution of `@cpu@`; expects CGEN/runtime macros and types such as `SIM_CPU`, `SCACHE`, `ARGBUF`, `GETIMEMUSI`, `SEM_SKIP_COMPILE`, `SET_CTI_VPC`, `SET_INSN_COUNT`, `CGEN_INSN_ATTRS`, `CGEN_ATTR_MASK`, `PROFILE_COUNT_INSN`, and `CGEN_TRACE_INSN_*`. Includes `sem-switch.c` when switch-based semantics are enabled.
- Integration role: this is the runtime consumer of the decoder. It fetches instruction words, invokes decode/extract, decides whether to build a parallel basic block, and runs semantic handlers with profiling/tracing and model timing around them.
- Risks: correctness depends on agreement between decode output, `fill_argbuf`, and semantic function signatures. The PBB path has explicit delayed-CTI handling; ISA control-flow corner cases depend on those attribute bits being accurate. Fast/full paths can diverge behaviorally if not generated from aligned semantic metadata.
- Study notes: this file is the best visible explanation of how `decode.c` fits into execution. The `support` section shows the exact lifecycle: fetch -> decode -> fill argbuf -> optional profiling/trace setup -> semantic dispatch -> model/tracing teardown.
