# Research: sources/bpf-next/samples/ftrace/ftrace-ops.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/ftrace/ftrace-ops.c`
- Purpose: benchmark/demo for ordinary `ftrace_ops` registration overhead under different numbers of ops and flags.
- Key symbols: module params control workload (`nr_function_calls`, `nr_ops_relevant`, `nr_ops_irrelevant`) and flags (`save_regs`, `assist_recursion`, `assist_rcu`, `check_count`, `persist`); `ops_alloc_init()` mass-registers filtered `ftrace_ops`; `tracee_relevant()` is the timed function.
- Dependencies/integration: uses classic `register_ftrace_function()`/`unregister_ftrace_function()` rather than direct trampolines.
- Risks/study notes: `ops_check()` appears buggy because it checks `ops->count` for every iteration instead of `ops[i].count`; `MODULE_PARM_DESC` names for recursion/RCU use misspelled identifiers; init intentionally returns `-EINVAL` when `persist` is false so the benchmark self-cleans instead of staying loaded.
